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

**Note:** This release version is currently supported on https://docs.zephyrproject.org/4.4.0/. Support for newer versions will be added in future releases.

**Supported Host OS**
- Ubuntu version 22.04/24.04 LTS and later
- Windows 10 or 11

**Zephyr Development Environments**

For development environment setup, please refer to the [Getting started](https://docs.zephyrproject.org/4.4.0/develop/getting_started/index.html) for Zephyr v4.4.0.

For getting the Zephyr source code step, please use the following command instead of the default west initialization command to get [wip_rcarsoc][wip_rcarsoc branch] repository:

- **Replace**: west init ~/zephyrproject,
- **by**: west init -m https://github.com/renesas/zephyr.git --mr wip_rcarsoc

**Work In Progress (WIP) branch**

| Branch name | Information |
| ------ | ------ |
| [ZephyrOS:wip_rcarsoc][wip_rcarsoc branch] | Includes Zephyr OS, device drivers, board support, and related components.|
| [hal_renesas:wip_rcarsoc][wip_rcarsoc HAL branch] | Includes the HAL layer of Renesas R-Car X5H SoC source code |

Release tag: https://github.com/renesas/zephyr/tree/wip_rcarsoc_20260810

## Supported Devices List

| Group name    | Chip Part Number/SoC Name |
| ------------- | ------------------------- |
| R-Car X5H     | r8a78000                  |

## Supported Boards List

| Board name (Zephyr board name) | Status | Samples and Demo hardware connection |
| ------------------------------ | ------ | ----- |
| R-Car X5H Ironhide | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] |

## HWIP and Driver List

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports (PFC/GPIO) | [GPIO][GPIO] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| I/O Ports (PFC/GPIO) | [Pinctrl][Pinctrl] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| SCIF1 (UART) | [UART][UART]| Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Generic Timer | [System Timer][System Timer] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Clock Controller | [Clock Control][Clock Control] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| I2C | [I2C][I2C] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| RT-DMAC <br> SYS-DMAC <br> Audio-DMAC <br> SCP-DMAC | [DMA][DMA] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| SSIU <br> SSI <br> ADG | [I2S][I2S] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| AK4619 | [Audio Codec][CODEC] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| TSNES <br> RSW3 <br> ETH-PCS | [Ethernet][Ethernet] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| MDIO | [MDIO][MDIO] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| DP83869 (Texas Instruments) | [Ethernet PHY][ETH-PHY] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Q32xx | [Ethernet PHY][ETH-PHY] | Will be available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Multi Protocol PHY | - | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| WWDT | [Watchdog][Watchdog] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Back-up Buffer (BKBUF) | - | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| - | [Power Management (Power Domain)][Power Domain] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| - | [Power Management (System Power)][System Power] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Reset Controller | [Reset Controller][Reset Controller] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| - | [ARM System Control and Management Interface (SCMI)][ARM SCMI] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| MFIS | [MBOX] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |

# Samples

Refer to the [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] section in the sidebar for instructions on executing the samples.

# Limitations

## Software

| No# | Zephyr Driver | Known Limitation |
| --- | ------------- | ---------------- |
| 1 | ARCH (Architecture) | The MPU implementation is available but has not yet been verifired on the X5H device (plan to verified in next release), please use it with care |
| 2 | I2C | DMA-based transfers are not supported. All I2C transactions are performed using CPU-driven transfer mode. |
| 3 | DMA | Cyclic transfer mode is not supported. Only Normal transfer modes are available.  <br> Peripheral transfer modes on RT-DMAC and SCP-DMAC are not currently supported.|
| 4 | Interrupt Controller | Dynamic and direct interrupt handling have not yet been tested, only static interrupt handling has been verified. |
| 5 | UART | Asynchronous APIs (DMA-based transfer) are not supported. |
| 6 | Clock Control | `clock_control_get_rate()` is not supported for the MDIO module. `clock_control_set_rate()`, `clock_control_async_on()`, and `clock_control_configure()` are not supported. |
| 7 | Ethernet | AVB/TSN features are not supported, including hardware timestamping for gPTP/PTP, Qav/CBS traffic shaping, VLAN PCP-based priority handling, scheduled traffic, AVTP/AVB support, and frame preemption. <br> Only basic routing (forwarding) is supported on RSwitch3, which is required by the Ethernet (TSNES) driver. |
| 8 | MDIO/Ethernet | A hardware resource conflict with U-Boot and Linux occurs when using ETH/MDIO driver, this issue will be solved by providing the patchese for U-Boot and Linux source to avoid the share resoures among cores. |
| 9 | MP-PHY | Only MP-PHY configuration for Ethernet is supported, other functions such as PCIe and USB are not supported. |
| 10 | Power Management (Power Domain) | Currently, only `pm_device_action_run()` supports `PM_DEVICE_ACTION_RESUME` and `PM_DEVICE_ACTION_SUSPEND` requests. Other APIs are not supported. |
| 11 | Power Management (System Power) | Currently, only `sys_reboot()` is supported, and it only handles `SYS_REBOOT_COLD`. `SYS_REBOOT_WARM` is not supported. |
| 12 | Reset Controller | The generic `reset_status()` API is not supported. Use the Renesas-specific `scmi_renesas_reset_status_get()` API instead. |
| 13 | MBOX | Only RT-RT and RT-SCP communication is supported in this release. RT-AP communication is not yet supported. |

## Hardware

| No# | Zephyr Driver | Known Limitation |
| --- | ------------- | ---------------- |
| 1 | DMA | Cyclic transfer mode is not supported. Only Normal transfer modes are available.|
| 2 | Clock Control | The `clock_control_async_on()` API is not supported, as it requires a hardware feature that is not currently available.|
| 3 | Audio Subsystem | Only half-duplex communication is supported, which is the minimum required to support the AK4619 codec on the X5H board (only one (SD) data line is available). <br> Only the SSI05 channel is supported, to match the current AK4619 support on the X5H board. <br> The 44.1 kHz sample rate cannot be tested, since the board uses a 24.576 MHz crystal. <br> The Ironhide X5H board lacks a DC bias circuit on the CN39 microphone input. Therefore, recording requires a self-powered microphone or a connection to audio line-out port of PC.|
| 4 | Watchdog | The Window Watchdog Timer (WWDT) cannot be stopped or reconfigured by software after the first trigger write. It only returns to the stopped state after reset release.|

# Next Release
| Release version         | Release date     | Release Scope                                          |
| ----------------------- | ---------------- | ------------------------------------------------------ |
| Phase3                  | Oct 30 2026      |**Support module:**  The plan is still under discussion.|


[wip_rcarsoc branch]: <https://github.com/renesas/zephyr/tree/wip_rcarsoc>
[wip_rcarsoc HAL branch]: <https://github.com/renesas/hal_renesas/tree/wip_rcarsoc>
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
[SCMI Clock Control]: <https://docs.zephyrproject.org/latest/doxygen/html/group__scmi__clk.html>
[SCMI Reset Domain]: <https://docs.zephyrproject.org/latest/doxygen/html/group__scmi__reset.html>
[Reset Controller]: <https://docs.zephyrproject.org/latest/hardware/peripherals/reset.html>
[Power Domain]: <https://docs.zephyrproject.org/latest/services/pm/power_domain.html>
[System Power]: <https://docs.zephyrproject.org/latest/services/pm/system.html>
[ARM SCMI]: <https://docs.zephyrproject.org/latest/hardware/firmware/arm-scmi.html>
[DMA]: <https://docs.zephyrproject.org/latest/hardware/peripherals/dma.html>
[CAN]: <https://docs.zephyrproject.org/latest/hardware/peripherals/can/index.html>
[Pinctrl]: <https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html>
[MBOX]: <https://docs.zephyrproject.org/latest/hardware/peripherals/mbox.html>
[Ethernet]: <https://docs.zephyrproject.org/latest/connectivity/networking/api/ethernet.html>
[ETH-PHY]: <https://docs.zephyrproject.org/latest/doxygen/html/group__ethernet__phy.html>
[USB]: <https://docs.zephyrproject.org/latest/connectivity/usb/index.html>
[I2S]: <https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html>
[CODEC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/audio/codec.html>
[MDIO]: <https://docs.zephyrproject.org/latest/hardware/peripherals/mdio.html>
[RTC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/rtc.html>
[Watchdog]: <https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html>
