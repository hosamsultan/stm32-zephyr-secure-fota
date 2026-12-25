# stm32-zephyr-secure-fota

Secure boot and firmware-over-the-air (FOTA) updates for STM32 on Zephyr RTOS, using MCUboot.

> **Status:** work in progress. See the [milestones](../../milestones) and [issues](../../issues) for the plan.

## Goals

- **Secure boot:** MCUboot only boots firmware signed with the project key (ECDSA P-256).
- **Safe updates:** test-swap with self-test and confirm; automatic rollback if a new image does not confirm itself.
- **FOTA:** image upload over UART with mcumgr (SMP), then over WiFi through an ESP32 bridge that is not trusted.
- **Anti-rollback:** security counter blocks downgrades to older signed images.
- **Hardening:** encrypted images, flash read-out protection (RDP) and bootloader write protection (WRP).
- **Threat model:** what is protected, what is not, and why.

## Hardware

- NUCLEO-F411RE (STM32F411RE, Cortex-M4, 512 KB flash, 128 KB RAM)
- ESP32 dev board (network bridge, later milestone)

## License

Apache-2.0
