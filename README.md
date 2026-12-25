# stm32-zephyr-secure-fota

Secure boot and firmware-over-the-air (FOTA) updates for STM32 on Zephyr RTOS, using MCUboot.

> **Status:** work in progress. See the [milestones](https://github.com/hosamsultan/stm32-zephyr-secure-fota/milestones) and [issues](https://github.com/hosamsultan/stm32-zephyr-secure-fota/issues) for the plan.
>
> **Source code:** developed in a private repository. This public repository holds the documentation and the roadmap, and is updated automatically from it.

## Goals

- **Secure boot:** MCUboot only boots firmware signed with the project key (ECDSA P-256).
- **Safe updates:** test-swap with self-test and confirm; automatic rollback if a new image does not confirm itself.
- **FOTA:** image upload over UART with mcumgr (SMP), then over WiFi through an ESP32 bridge that is not trusted.
- **Anti-rollback:** security counter blocks downgrades to older signed images.
- **Hardening:** encrypted images, flash read-out protection (RDP) and bootloader write protection (WRP).
- **Threat model:** what is protected, what is not, and why.

## How it works

Every firmware image is signed by the developer. Everything between the developer and the device (update server, WiFi, the ESP32 bridge, the UART link) is treated as **untrusted** and only moves bytes: the STM32's MCUboot verifies the signature, version and integrity **on the device** before anything runs. A failed update rolls back automatically.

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

More diagrams (components, chain of trust, flash layout, update sequences, boot decision, threats): **[docs/architecture.md](docs/architecture.md)**.

## Hardware

- NUCLEO-F411RE (STM32F411RE, Cortex-M4, 512 KB flash, 128 KB RAM)
- ESP32 dev board (network bridge, later milestone)

## License

Apache-2.0
