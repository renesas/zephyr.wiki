# Table of contents

- [Table of contents](#table-of-contents)
- [Overview](#overview)
  - [System Requirements](#system-requirements)
  - [Supported Devices List](#supported-devices-list)
  - [Supported Boards List](#supported-boards-list)
  - [HWIP and Driver List](#hwip-and-driver-list)
- [Samples](#samples)
- [Limitations](#limitations)
- [Next Release](#next-release)

---

# Overview

This page describes the content of R-Car X5H Automotive System-on-Chip (SoC) Zephyr components, restrictions, and points for caution. <br>
This product is an Alpha version of a product under development. Please read the following notes carefully before using this product.

## System Requirements

**Note 1:** To run Zephyr images on the R-Car X5H device, the required software and tools must be obtained from the [Gen5 SDK 4.32.0](https://renesasgroup.sharepoint.com/sites/Gen5-SW_Development/SitePages/Gen5-SDKv4.32.0-Release.aspx) release package. If you need access to the appropriate sources, please contact us. <br>
**Note 2:** This page provides supplementary documentation customized for Zephyr: [R-CarX5H_MDP_SDK1_StartupGuide.pdf](https://github.com/user-attachments/files/27801605/R-CarX5H_MDP_SDK1_StartupGuide.pdf). Please refer to it for a quick start. <br>
**Note 3:** This release version is currently supported on https://docs.zephyrproject.org/4.3.0/. Support for newer versions will be added in future releases.

**Supported Host OS**
- Ubuntu version 24.04 LTS and later
- Windows 10 or 11

**Zephyr Development Environments**

For development environment setup, please refer to the [Getting started](https://docs.zephyrproject.org/4.3.0/develop/getting_started/index.html) for Zephyr v4.3.0.

For getting the Zephyr source code step, please use the following command instead of the default west initialization command to get [wip_rcarsoc][wip_rcarsoc branch] repository:

- **Replace**: west init ~/zephyrproject,
- **by**: west init -m https://github.com/renesas/zephyr.git --mr wip_rcarsoc

**Work In Progress (WIP) branch**

| Branch name | Information |
| ------ | ------ |
| [ZephyrOS:wip_rcarsoc][wip_rcarsoc branch] | Includes Zephyr OS, device drivers, board support, and related components.|

Release tag: https://github.com/renesas/zephyr/tree/wip_rcarsoc_20260514

## Supported Devices List

| Group name    | Number of pins | Chip Part Number/SoC Name | Chip Version|
| ------------- | -------------- | ------------------------- | ----------- |
| R-Car X5H     | 55 x 55          | R8A7800                   | 1.0         |

## Supported Boards List

| Board name (Zephyr board name) | Status | Samples and Demo hardware connection |
| ------------------------------ | ------ | ----- |
| R-Car X5H Ironhide | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] |

## HWIP and Driver List

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports | [GPIO][GPIO] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| I/O Ports | [Pinctrl][Pinctrl] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| SCIF1 (UART) | [UART][UART]| Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Generic Timer | [System Timer][System Timer] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Clock Controller | [Clock Control][Clock Control] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |

# Samples

Refer to the [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] section in the sidebar for instructions on executing the samples.

# Limitations

The supported modules currently utilize only the hardware resources (e.g., channels and port pins) available on the R-Car X5H Ironhide board. Full hardware support will be included in the end of July/End release

# Next Release
| Release version         | Release date     | Release Scope              |
| ---------------------- | --------------- | -------------------------- |
| Phase2                 | July 31 2026    |**Support modules list:**  I2S (SSIU, ADG), I2C, Audio-Codec (AK4619), Ethernet (TSNES), PHY, MDIO, Ethernet (RSW3 – Forwarding feature), DMA (Audio-DMAC) and Sub-system Audio. <br> **Zephyr version:** [4.4.0](https://docs.zephyrproject.org/4.4.0) <br>  <br> **Note:** The plan is still under discussion and may be adjusted.|


[wip_rcarsoc branch]: <https://github.com/renesas/zephyr/tree/wip_rcarsoc>
[R-Car X5H Ironhide HW connection link]: <https://github.com/renesas/zephyr/wiki/R-Car-X5H-Ironhide-Sample-and-Demo-hardware-configuration>

[GPIO]: <https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html>
[UART]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[SPI]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[I2C]: <https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html>
[PWM]: <https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html>
[Counter]: <https://docs.zephyrproject.org/latest/hardware/peripherals/counter.html>
[ADC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/adc.html>
[Flash]: <https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html>
[System Timer]: <https://docs.zephyrproject.org/latest/doxygen/html/group__clock__apis.html>
[Clock Control]: <https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html>
[DMA]: <https://docs.zephyrproject.org/latest/hardware/peripherals/dma.html>
[CAN]: <https://docs.zephyrproject.org/latest/hardware/peripherals/can/index.html>
[Pinctrl]: <https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html>
[MBOX]: <https://docs.zephyrproject.org/latest/hardware/peripherals/mbox.html>
[Ethernet]: <https://docs.zephyrproject.org/latest/connectivity/networking/api/ethernet.html>
[USB]: <https://docs.zephyrproject.org/latest/connectivity/usb/index.html>
[I2S]: <https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html>
[RTC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/rtc.html>
[Watchdog]: <https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html>