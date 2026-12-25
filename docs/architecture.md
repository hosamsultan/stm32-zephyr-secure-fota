# Architecture

> **Status:** these diagrams show the **target design**. Nothing is implemented yet. Progress is tracked in the [milestones](https://github.com/hosamsultan/stm32-zephyr-secure-fota/milestones).

Contents:

1. [The big picture](#1-the-big-picture)
2. [System components](#2-system-components)
3. [Chain of trust](#3-chain-of-trust)
4. [Flash layout](#4-flash-layout-stm32f411re)
5. [Build, sign and release](#5-build-sign-and-release)
6. [FOTA over UART](#6-fota-over-uart)
7. [Network FOTA through the ESP32 bridge](#7-network-fota-through-the-esp32-bridge)
8. [Failed update and automatic rollback](#8-failed-update-and-automatic-rollback)
9. [Image states](#9-image-states)
10. [MCUboot boot decision](#10-mcuboot-boot-decision)
11. [Threats and defenses](#11-threats-and-defenses)

---

## 1. The big picture

The developer signs every firmware image with a private key that never leaves their control. Everything between the developer and the device (update server, WiFi network, ESP32 bridge, UART link) counts as **untrusted** and only carries bytes. The STM32 trusts nothing it receives: **MCUboot checks the signature on the device** before it runs any image. A compromised server or bridge can delay an update, but it cannot install its own firmware.

```mermaid
flowchart LR
    subgraph TRUSTED_DEV["Trusted: developer"]
        DEV["Developer"] --> SIGN["imgtool sign<br/>ECDSA P-256 private key"]
    end

    subgraph UNTRUSTED["Untrusted: transport"]
        SRV["Update server<br/>HTTP / MQTT"]
        ESP["ESP32 bridge<br/>WiFi to UART"]
        PC["Host PC<br/>mcumgr over UART"]
    end

    subgraph TRUSTED_DEV2["Trusted: device"]
        BOOT["MCUboot<br/>public key + verify"]
        APP["Zephyr application"]
    end

    SIGN -- "signed, encrypted image" --> SRV
    SIGN -- "signed, encrypted image" --> PC
    SRV --> ESP
    ESP -- "SMP over UART:<br/>image written to slot1" --> APP
    PC -- "SMP over UART:<br/>image written to slot1" --> APP
    APP -- "reset" --> BOOT
    BOOT -- "boots the new image only if signature,<br/>version and integrity are valid" --> APP

    style TRUSTED_DEV fill:#e6f4ea,stroke:#2e7d32
    style TRUSTED_DEV2 fill:#e6f4ea,stroke:#2e7d32
    style UNTRUSTED fill:#fdecea,stroke:#c62828,stroke-dasharray: 5 5
```

## 2. System components

The project has three parts: **host side** (build, signing and update tools, all run from the [embedded-dev-images](https://github.com/hosamsultan/embedded-dev-images) Docker image), **network side** (update server and ESP32 bridge), and **device side** (MCUboot and the Zephyr application on the NUCLEO-F411RE). Only the application talks SMP. MCUboot never touches the network, so it stays small and its attack surface stays minimal.

```mermaid
flowchart TB
    subgraph HOST["Host side"]
        direction LR
        CI["GitHub Actions CI<br/>embedded-dev-images: zephyr"]
        WEST["west build --sysbuild"]
        IMGTOOL["imgtool<br/>sign + encrypt"]
        MCUMGR["mcumgr / update script"]
        CI --> WEST --> IMGTOOL
    end

    subgraph NET["Network side"]
        direction LR
        SERVER["Update server<br/>stores signed images"]
        subgraph ESP32["ESP32 bridge firmware"]
            WIFI["WiFi + HTTP/MQTT client"]
            SMPC["SMP client"]
            WIFI --> SMPC
        end
        SERVER --> WIFI
    end

    subgraph DEVICE["STM32F411RE"]
        direction TB
        subgraph APPL["Application in slot0 (Zephyr)"]
            SMP["mcumgr SMP server<br/>image + os groups"]
            SHELL["Shell + version"]
            SELFTEST["Self-test + confirm"]
            WDT["Watchdog"]
        end
        BOOTL["MCUboot<br/>verify, swap, revert"]
        FLASH[("Flash<br/>boot / slot0 / slot1 / scratch / storage")]
        SMP -- "write image to slot1" --> FLASH
        BOOTL -- "verify + swap" --> FLASH
        BOOTL --> APPL
    end

    IMGTOOL --> SERVER
    IMGTOOL --> MCUMGR
    MCUMGR -- "UART (ST-Link VCP)" --> SMP
    SMPC -- "UART" --> SMP
```

## 3. Chain of trust

Each stage checks the next stage before handing over control. Hardware option bytes protect MCUboot: **RDP level 1** stops the debugger from reading flash, and **WRP** stops anyone from erasing or rewriting sectors 0-3, even from the application itself. MCUboot holds only the **public** key and checks every image against it.

```mermaid
flowchart TB
    HW["STM32F411 option bytes<br/>RDP level 1 + WRP on sectors 0-3"]
    MCB["MCUboot in sectors 0-3<br/>immutable, holds public key"]
    IMG["Application image<br/>ECDSA P-256 signature + security counter"]
    RUN["Running firmware"]

    HW -- "protects" --> MCB
    MCB -- "verifies signature,<br/>hash and security counter" --> IMG
    IMG -- "only then" --> RUN

    KEY["Private signing key<br/>kept offline / CI secret,<br/>never in the repo"]
    KEY -. "signs" .-> IMG
```

## 4. Flash layout (STM32F411RE)

The F411 has 512 KB of flash in **unequal sectors** (4 x 16 KB, 1 x 64 KB, 3 x 128 KB), and each MCUboot slot must align to sector boundaries. That limits the application to **128 KB**, and swap-using-scratch needs a scratch area as large as the largest sector (128 KB). The upstream board files define no MCUboot partitions, so the project adds its own devicetree overlay (issue #2).

```mermaid
flowchart LR
    A["<b>boot</b><br/>MCUboot<br/>64 KB"] --- B["<b>storage</b><br/>settings<br/>64 KB"] --- C["<b>slot0</b><br/>running image<br/>128 KB"] --- D["<b>slot1</b><br/>update<br/>128 KB"] --- E["<b>scratch</b><br/>swap area<br/>128 KB"]

    style A fill:#fdecea,stroke:#c62828
    style B fill:#eceff1,stroke:#546e7a
    style C fill:#e6f4ea,stroke:#2e7d32
    style D fill:#e3f2fd,stroke:#1565c0
    style E fill:#fff8e1,stroke:#f9a825
```

| Partition | Address range | Size | Sectors | Notes |
|---|---|---|---|---|
| boot | 0x00000 - 0x0FFFF | 64 KB | 0-3 (4 x 16 KB) | MCUboot, write-protected (WRP) |
| storage | 0x10000 - 0x1FFFF | 64 KB | 4 | settings / NVS |
| slot0 | 0x20000 - 0x3FFFF | 128 KB | 5 | primary: the running image |
| slot1 | 0x40000 - 0x5FFFF | 128 KB | 6 | secondary: downloaded update |
| scratch | 0x60000 - 0x7FFFF | 128 KB | 7 | temporary area used during swap |

## 5. Build, sign and release

CI builds MCUboot and the application together with sysbuild, inside the same Docker image developers use locally, so builds are reproducible. Pull requests sign with a **development key**. Release images are signed with the production key, which lives outside the repository (offline, or as an encrypted CI secret), and get a higher security counter.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub repo
    participant CI as CI (embedded-dev-images: zephyr)
    participant Key as Signing key (outside repo)
    participant Rel as Release / update server

    Dev->>GH: push branch, open PR
    GH->>CI: trigger workflow
    CI->>CI: west build --sysbuild (MCUboot + app)
    CI->>CI: sign with dev key, run tests
    CI-->>GH: status check + artifacts
    Dev->>GH: merge PR, tag v1.2.0
    GH->>CI: release workflow
    CI->>Key: request production signature
    Key-->>CI: imgtool sign (ECDSA P-256, version, security counter) + encrypt (ECIES-P256)
    CI->>Rel: publish app.signed.encrypted.bin
```

## 6. FOTA over UART

The host uploads the new image through the **running application** while it keeps working normally. The image goes into slot1 and is marked as **test**. After a reset, MCUboot checks it and swaps the two slots. The new image then runs its own self-test and **confirms** itself only if everything works. Until it confirms, the old image stays saved in slot1.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Host as Host (mcumgr)
    participant App as Running app (SMP server)
    participant Flash as Flash slots
    participant Boot as MCUboot

    User->>Host: update app.signed.bin
    Host->>App: image upload (chunks over UART)
    App->>Flash: write chunks to slot1
    Host->>App: image list
    App-->>Host: slot1 hash, version
    Host->>App: image test (hash)
    App->>Flash: mark slot1 as pending (test)
    Host->>App: reset
    App->>Boot: reboot
    Boot->>Flash: verify slot1 signature + security counter
    Boot->>Flash: swap slot0 and slot1 using scratch
    Boot->>App: boot new image (unconfirmed)
    App->>App: self-test (shell, LED, button, UART)
    App->>Flash: boot_write_img_confirmed()
    Host->>App: image list
    App-->>Host: new image active + confirmed
```

## 7. Network FOTA through the ESP32 bridge

The ESP32 handles WiFi and downloads, then forwards the image to the STM32 with the same SMP commands the host uses. It **holds no keys and makes no security decisions**. If the ESP32 is compromised, the worst it can do is send a bad image, and MCUboot will reject it.

```mermaid
sequenceDiagram
    autonumber
    participant Srv as Update server
    participant ESP as ESP32 bridge (untrusted)
    participant App as STM32 app (SMP server)
    participant Boot as MCUboot

    ESP->>Srv: check for update (HTTP / MQTT)
    Srv-->>ESP: v1.3.0 available, size, hash
    ESP->>Srv: download app.signed.encrypted.bin
    Srv-->>ESP: image
    ESP->>App: SMP image upload over UART
    App-->>ESP: upload complete
    ESP->>App: SMP image test + reset
    App->>Boot: reboot
    alt signature and security counter valid
        Boot->>App: swap and boot v1.3.0
        App->>App: self-test, confirm
        App-->>ESP: status: v1.3.0 confirmed
        ESP->>Srv: report success
    else invalid image
        Boot->>Boot: reject slot1, keep v1.2.0
        App-->>ESP: status: still v1.2.0
        ESP->>Srv: report failure
    end
```

## 8. Failed update and automatic rollback

If a new image crashes or hangs before it confirms itself, the watchdog resets the board. MCUboot sees that the image never confirmed and **swaps the old image back**. The device never stays stuck on broken firmware, and nobody needs physical access to recover it.

```mermaid
sequenceDiagram
    autonumber
    participant Boot as MCUboot
    participant New as New image v1.3.0
    participant WDT as Watchdog
    participant Old as Previous image v1.2.0

    Boot->>New: boot after test swap (unconfirmed)
    New->>WDT: start watchdog
    New->>New: self-test fails / firmware hangs
    Note over New: boot_write_img_confirmed() is never called
    WDT->>Boot: watchdog reset
    Boot->>Boot: slot0 image not confirmed: revert
    Boot->>Boot: swap slots back using scratch
    Boot->>Old: boot v1.2.0 (confirmed)
    Old-->>Old: report failed update
```

## 9. Image states

An update goes through a few states, all stored in the MCUboot trailer at the end of each slot. **Test** gives the new image one boot to prove itself. **Permanent** installs it without that check, and is only for recovery or development. A confirmed image becomes the new baseline.

```mermaid
stateDiagram-v2
    [*] --> Uploaded: SMP upload to slot1
    Uploaded --> Pending: image test
    Uploaded --> PendingPermanent: image confirm (permanent)
    Uploaded --> Rejected: invalid signature / version on reset

    Pending --> Testing: reset, MCUboot verifies and swaps
    PendingPermanent --> Confirmed: reset, MCUboot verifies and swaps

    Testing --> Confirmed: self-test passes, app confirms
    Testing --> Reverted: reset before confirm (crash, watchdog, power loss)

    Reverted --> [*]: previous image runs again
    Rejected --> [*]: slot1 ignored, current image keeps running
    Confirmed --> [*]: new baseline
```

## 10. MCUboot boot decision

On every reset MCUboot runs the same checks. An image that fails **any** check never runs. If the primary slot itself turns out to be invalid and no valid image is left, the board stays in the bootloader instead of running untrusted code.

```mermaid
flowchart TD
    RST(["Reset"]) --> SWAP{"Swap pending<br/>for slot1?"}

    SWAP -- yes --> VER1{"slot1 signature<br/>and hash valid?"}
    VER1 -- no --> ERASE["Mark slot1 invalid"] --> PRIM
    VER1 -- yes --> CNT{"Security counter not lower<br/>than stored counter?"}
    CNT -- no --> ERASE
    CNT -- yes --> DO_SWAP["Decrypt and swap<br/>slot0 and slot1 via scratch"] --> PRIM

    SWAP -- no --> REV{"slot0 booted in test<br/>mode and not confirmed?"}
    REV -- yes --> REVERT["Swap back:<br/>restore previous image"] --> PRIM
    REV -- no --> PRIM

    PRIM{"slot0 signature<br/>and hash valid?"}
    PRIM -- yes --> BOOT(["Jump to application"])
    PRIM -- no --> HALT(["Stay in bootloader:<br/>never run untrusted code"])
```

## 11. Threats and defenses

Each likely attack maps to the defense that blocks it. Some attacks fall outside what the STM32F411 can stop: the chip has **no hardware root of trust**, no TrustZone, and published fault-injection (glitch) attacks can bypass RDP on the F4 family. The full threat model (issue #14) covers these limits and what would change on STM32H5/U5.

```mermaid
flowchart LR
    subgraph ATTACKS["Attacks"]
        A1["Tampered or forged image"]
        A2["Downgrade to an old,<br/>vulnerable signed image"]
        A3["Compromised server<br/>or ESP32 bridge"]
        A4["Reading firmware<br/>through the debug port"]
        A5["Overwriting the bootloader"]
        A6["Sniffing the update<br/>to reverse-engineer it"]
        A7["Bricking with a broken update"]
    end

    subgraph DEFENSES["Defenses"]
        D1["MCUboot ECDSA P-256<br/>signature check"]
        D2["Security counter<br/>(anti-rollback)"]
        D3["Device-side verification:<br/>transport is untrusted"]
        D4["RDP level 1"]
        D5["WRP on sectors 0-3"]
        D6["ECIES-P256<br/>image encryption"]
        D7["Test swap + watchdog<br/>+ automatic revert"]
    end

    A1 --> D1
    A2 --> D2
    A3 --> D3
    A3 --> D1
    A4 --> D4
    A5 --> D5
    A6 --> D6
    A7 --> D7
```

| Threat | Defense | Residual risk on STM32F411 |
|---|---|---|
| Tampered / forged image | ECDSA P-256 signature check in MCUboot | Private key theft (key is kept outside the repo) |
| Downgrade attack | Security counter | Counter stored in flash, not in OTP/hardware |
| Compromised server / ESP32 | Device verifies everything, bridge holds no keys | Denial of service (updates can be blocked) |
| Firmware read-out via debugger | RDP level 1 | Published glitch attacks on F4 RDP |
| Bootloader overwrite | WRP on sectors 0-3 | Same as RDP (physical attacker) |
| Reverse engineering of updates | ECIES-P256 encryption | Decryption key is stored in MCUboot flash |
| Broken update bricks device | Test swap, watchdog, revert | Power loss during swap is handled by MCUboot's resumable swap |
