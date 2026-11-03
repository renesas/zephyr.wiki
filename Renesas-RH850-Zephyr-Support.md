The following content in this page describes current Zephyr support status for Renesas RH850 Automotive MCU family, for detail about RH850 MCUs, please visit [RH850 Automotive Microcontrollers (MCUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rh850-automotive-mcus)

# Table of contents

- [Table of contents](#table-of-contents)
- [Overview](#overview)
  - [System Requirements](#system-requirements)
  - [Supported Device List](#supported-device-list)
  - [Supported Board List](#supported-board-list)
  - [HWIP and Driver List](#hwip-and-driver-list)
- [Build and Flash guideline](#build-and-flash-guideline)
- [Limitations](#limitations)
- [Next Release](#next-release)

---------------------------------------------------------------------------------

# Overview

This page describes the content of Renesas RH850 MCU Zephyr components, restrictions and points for caution.  <br> This product is an Beta version of the product under development.  Please read the following notes carefully before using this product.

Latest release tag: [wip_rh850_260630](https://github.com/renesas/zephyr/releases/tag/wip_rh850_260630)

## System Requirements

The Renesas RH850 MCU is currently supported on [Zephyr latest](https://docs.zephyrproject.org/).

**Supported Host OS**
- Ubuntu version 24.04 LTS and later
- Windows 10 or later

**Development Environments**

For development environment setup, please refer to the [Getting started](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).

For getting the Zephyr source code step, please use the following command instead of the default west initialization command to get [wip_rh850][wip_rh850 branch] repository:

- **Replace**: west init ~/zephyrproject,
- **by**: west init -m https://github.com/renesas/zephyr.git --mr wip_rh850

**Additional Software Preparation:**

- Download and install a release v3.20.2 or newer of IAR toolchain for RH850: https://www.iar.com/embedded-development-tools
- Download and install Renesas Flash Programmer: https://www.renesas.com/en/software-tool/renesas-flash-programmer-programming-gui

**NOTE:**

- Please make sure that the installed softwares are added into environment PATH
- IAR tool chain is commercial of toolchain suit so please register IAR license before to use it in this product. Please refer below related IAR toolchain:
  - https://www.iar.com/support/iar-educational-license/
  - https://docs.zephyrproject.org/latest/develop/toolchains/iar_arm_toolchain.html

**Work In Progress (WIP) branch**

| Branch name                                   | Information                                                                |
| --------------------------------------------- | -------------------------------------------------------------------------- |
| [ZephyrOs:wip_rh850][wip_rh850 branch]        | Includes Zephyr OS, device drivers, board support, and related components. |
| [hal_renesas:wip_rh850][wip_rh850 HAL branch] | Includes the HAL layer of Renesas RH850 Automotive MCU FSP source code     |

## Supported Device List

| Group name  | Number of pins | Chip Part Number/SoC Name |
| ----------- | -------------- | ------------------------- |
| RH850 U2A16 | 292            | R7F702300AFABA-C          |
| RH850 U2A16 | 292            | R7F702300BFABA-C          |
| RH850 U2A16 | 292            | R7F702300EABA-C           |
| RH850 U2A16 | 373            | R7F702300AEBBB-C          |
| RH850 U2A16 | 373            | R7F702300BEBBB-C          |
| RH850 U2A16 | 373            | R7F702300EBBB-C           |
| RH850 U2A16 | 516            | R7F702300AEBBC-C          |
| RH850 U2A16 | 516            | R7F702300BEBBC-C          |
| RH850 U2A16 | 516            | R7F702300EBBG-C           |
| RH850 U2A6  | 144            | R7F702302FAFM-C           |
| RH850 U2A6  | 156            | R7F702302FABD-C           |
| RH850 U2A6  | 176            | R7F702302FAFK-C           |
| RH850 U2A6  | 292            | R7F702302FABB-C           |
| RH850 U2A8  | 292            | R7F702301AFABG-C          |
| RH850 U2A8  | 292            | R7F702301BFABG-C          |
| RH850 U2A8  | 292            | R7F702301EABG-C           |
| RH850 U2A8  | 373            | R7F702301AEBBA-C          |
| RH850 U2A8  | 373            | R7F702301BEBBA-C          |
| RH850 U2A8  | 373            | R7F702301EBBA-C           |
| RH850 U2B10 | 292            | R7F70254xAFABB-C          |
| RH850 U2B10 | 292            | R7F70254xFABB-C           |
| RH850 U2B10 | 373            | R7F70254xAFABA-C          |
| RH850 U2B10 | 373            | R7F70254xFABA-C           |
| RH850 U2B10 | 468            | R7F70254xAFABG-C          |
| RH850 U2B10 | 468            | R7F70254xFABG-C           |
| RH850 U2B6  | 292            | R7F70255xAFABB-C          |
| RH850 U2B6  | 292            | R7F70255xBFABB-C          |
| RH850 U2B6  | 292            | R7F70255xFABB-C           |
| RH850 U2C2  | 100            | R7F702608AFAFD-C          |
| RH850 U2C2  | 144            | R7F702615AFAFB-C          |
| RH850 U2C2  | 144            | R7F702615AFAFM-C          |
| RH850 U2C4  | 100            | R7F702606AFAFD-C          |
| RH850 U2C4  | 100            | R7F702613AFAFD-C          |
| RH850 U2C4  | 100            | R7F702616AFAFD-C          |
| RH850 U2C4  | 144            | R7F702606AFAFB-C          |
| RH850 U2C4  | 144            | R7F702606AFAFM-C          |
| RH850 U2C4  | 144            | R7F702614AFAFB-C          |
| RH850 U2C4  | 144            | R7F702614AFAFM-C          |
| RH850 U2C4  | 144            | R7F702616AFAFB-C          |
| RH850 U2C4  | 144            | R7F702616AFAFM-C          |
| RH850 U2C4  | 292            | R7F702606AFABB-C          |
| RH850 U2C4  | 292            | R7F702613AFABB-C          |
| RH850 U2C4  | 292            | R7F702616AFABB-C          |
| RH850 U2C8  | 292            | R7F702600AFABB-C          |

## Supported Board List

| Board name (Zephyr board name)                                                       | Status                                                    | Samples and demo Hardware connection                                                       |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [Y-RH850-U2A-516PIN-PB-T1-V1][Y-RH850-U2A-516PIN-PB-T1-V1 link] (pb_rh850u2a_516pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2A-516PIN Sample and Demo hardware configuration][RH850-U2A-516PIN-HW connection] |
| [Y-RH850-U2A-373PIN-PB-T1-V1][Y-RH850-U2A-373PIN-PB-T1-V1 link] (pb_rh850u2a_373pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2A-292PIN-PB-T1-V2][Y-RH850-U2A-292PIN-PB-T1-V2 link] (pb_rh850u2a_292pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2A-176PIN-PB-T1-V1][Y-RH850-U2A-176PIN-PB-T1-V1 link] (pb_rh850u2a_176pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2A-156PIN-PB-T1-V1][Y-RH850-U2A-156PIN-PB-T1-V1 link] (pb_rh850u2a_156pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2A-144PIN-PB-T1-V1][Y-RH850-U2A-144PIN-PB-T1-V1 link] (pb_rh850u2a_144pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2B-468PIN-PB-T1-V1][Y-RH850-U2B-468PIN-PB-T1-V1 link] (pb_rh850u2b_468pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2B-468PIN Sample and Demo hardware configuration][RH850-U2B-468PIN-HW connection] |
| [Y-RH850-U2B-373PIN-PB-T1-V1][Y-RH850-U2B-373PIN-PB-T1-V1 link] (pb_rh850u2b_373pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2B-292PIN-PB-T1-V1][Y-RH850-U2B-292PIN-PB-T1-V1 link] (pb_rh850u2b_292pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2B-292PIN Sample and Demo hardware configuration][RH850-U2B-292PIN-HW connection] |
| [Y-RH850-U2C-292PIN-PB-T1-V1][Y-RH850-U2C-292PIN-PB-T1-V1 link] (pb_rh850u2c_292pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2C-292PIN Sample and Demo hardware configuration][RH850-U2C-292PIN-HW connection] |
| [Y-RH850-U2C-144PIN-PB-T1-V1][Y-RH850-U2C-144PIN-PB-T1-V1 link] (pb_rh850u2c_144pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-RH850-U2C-100PIN-PB-T1-V1][Y-RH850-U2C-100PIN-PB-T1-V1 link] (pb_rh850u2c_100pin) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | - |
| [Y-ASK-RH850U2A][Y-ASK-RH850U2A link] (y_ask_rh850u2a) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [RH850/U2A Starter Kit hardware configuration](https://github.com/renesas/zephyr/wiki/RH850-U2A-Starter-Kit-Sample-and-Demo-hardware-configuration) |
| [Y-ASK-RH850U2B][Y-ASK-RH850U2B link] (y_ask_rh850u2b) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [RH850/U2B Starter Kit hardware configuration](https://github.com/renesas/zephyr/wiki/RH850-U2B-Starter-Kit-Sample-and-Demo-hardware-configuration) |
| [Y-ASK-RH850U2C][Y-ASK-RH850U2C link] (y_ask_rh850u2c) | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [RH850/U2C Starter Kit hardware configuration](https://github.com/renesas/zephyr/wiki/RH850-U2C-Starter-Kit-Sample-and-Demo-hardware-configuration) |

## HWIP and Driver List

The "Description of change" column compares this release with the previous release tag [wip_rh850_260630](https://github.com/renesas/zephyr/releases/tag/wip_rh850_260630):

- **No changes**: the module was available in the previous release and is not changed.
- **Support new features**: the module was available in the previous release and gains new features in this release.
- **Bug fixes and Improvement**: the module was available in the previous release and has bug fixes or improvements in this release.
- **Initial version**: the module is added in this release.


| Renesas HW IP | Mapping to Zephyr | Status | Board | Description of change |
| ------------------ | ------------------------------------ | --------------------------------------------------------- | --------------------- | --- |
| ADCK/ADCJ | [ADC][ADC] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Support new features |
| RS-CANFD | [CAN][CAN] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Support new features |
| Clock control | [Clock Control][Clock Control] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Support new features |
| OSTM | [Counter][Counter] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| KCRC | [CRC][CRC] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| DMAC | [DMA][DMA] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| Ethernet T1S | [Ethernet][Ethernet] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | only RH850 U2C4/U2C8 | Bug fixes and Improvement |
| Ethernet PHY | [Ethernet][Ethernet] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | only RH850 U2B6/U2B10/U2C4/U2C8 | Bug fixes and Improvement (CT25205) <br> Initial version (generic MII PHY used by Ethernet TSN) |
| External Interrupt | Interrupt Controller | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| RIIC | [I2C][I2C] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All devices except RH850 U2B6 (R7F70255x) | Bug fixes and Improvement |
| I/O Ports | [GPIO][GPIO] <br> [Pinctrl][Pinctrl] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| OSTM | [System Timer][System Timer] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| RLIN3 (UART) | [UART][UART] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| RTCA | [RTC][RTC] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | RH850 U2A and U2C (not available on U2B) | Bug fixes and Improvement |
| MSPI | [SPI][SPI] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| WDTB | [Watchdog][Watchdog] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Bug fixes and Improvement |
| TAUD | [PWM][PWM] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Support new features |
| TAUD (3-phase PWM) | PWM3P | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All devices except R7F702302 156-pin and 144-pin (no PWM3P). R7F702302 176-pin has PWM3P0 only | Initial version |
| PIC | PIC | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Initial version |
| Ethernet TSN | [Ethernet][Ethernet] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | only RH850 U2B6/U2B10/U2C4/U2C8 | Initial version |
| SSIF (I2S) | [I2S][I2S] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | RH850 U2C only | Initial version |
| PSI5 | [PSI5][PSI5] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | RH850 U2A, RH850 U2B10 (R7F70254x), RH850 U2C | Initial version |
| RSENT (SENT) | [SENT][SENT] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | All available devices | Initial version |


--------------------------------------------------------------------------------------------------------------------

# Build and Flash guideline

Following steps are required for build and flashing Zephyr binary image to Renesas RH850 MCU U2x board.

Currently RH850 arch hasn't support on Zephyr SDK yet, so we need to setup IAR RH850 toolchain.

**Build environment setup:**

- Set Zephyr toolchain variant to IAR: `$ export ZEPHYR_TOOLCHAIN_VARIANT=iar`

- Export IAR toolchain PATH for Zephyr build system:   `$ export IAR_TOOLCHAIN_PATH=<path/to/your/rh850>`

  e.g

  `$ export IAR_TOOLCHAIN_PATH=/opt/toolchains/IAR/ewrh850-3.20.2/bin/rh850`

**Build command:**
- When executing the build command on a different board, replace the board name/SoC name (pb_rh850u2b_292pin/r7f70254xafabb-c) with the corresponding target values.
   - Please refer to the [Supported Device List](#supported-device-list) table for the list of supported SoC name.
   - Please refer to the [Supported Board List](#supported-board-list) table for the list of supported Board name.

  e.g:  `$ west build -b pb_rh850u2b_292pin/r7f70254xafabb-c -p always samples/hello_world`

- Once the build is completed successfully, apply the common flash command as described below:

**Flash command:**
  `$ west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"`

**Samples**

Refer to the “RH850 Sample and Demo Hardware Configuration” section in the sidebar for instructions on executing the sample for each board.

---------------------------------------------------------------------------------

# Limitations
| No  | Item         | Description of limitations |
| --- | ------------ | -------------------------- |
| 1   | UART         | When running at a baud rate of 1 Mbps, the processing time is slower than the rate at which new bytes are received, causing an overrun error. |
| 2   | ADC          | The ADC multicycle feature is not supported. <br> External analog multiplexer control is not supported. <br> Hardware trigger source selection is supported in asynchronous ADC read mode; however, it has not been validated and tested. <br> ADC stream support is currently validated using DMA transfer mode only. Testing has been limited to the standard Zephyr ADC stream sample, and other usage scenarios have not yet been fully verified. <br> Complete LPS low-power ADC operation is not supported. The ADC-side LPS trigger selector in FSP is not sufficient for complete LPS/low-power operation. |
| 3   | CANFD        | Listen-only, one-shot and triple-sampling modes are not supported in the current integration. <br> Common FIFO TX mode is not supported; transmission uses priority TX queues. |
| 4   | PWM          | PWM output and capture functions are supported only by TAUD Unit 0. <br> Synchronized channels under the same primary channel share the same PWM period. |
| 5   | I2C          | Controller (master) mode only; target (slave) mode is not supported. <br> Supported bus speeds are Standard, Fast and Fast-plus; High-speed mode is not supported. <br> Transfers are blocking only (no asynchronous API); no bus-recovery support. |
| 6   | RTC          | Calendar years are limited to 2000-2099, with one-second resolution. <br> One alarm supports minute, hour and weekday matching only. |
| 7   | Ethernet T1S | One TX queue and one RX queue. <br> When the destination address filter is enabled, the table is programmed once at open and is not updated at runtime when the network stack joins or leaves multicast groups. |
| 8   | PWM3P        | The three phases (U/V/W) share one period and one deadtime, and enable/disable applies to all six outputs at once. |
| 9   | PIC          | No runtime API. The PIC is configured once at boot time and cannot be reconfigured at runtime. <br> Only the TAUD input control, TAUD INT signal, triangle-wave PWM and ADC hardware trigger routing are supported; other PIC routes are not. <br> Available TAUD units, INT signal outputs, ADC units and scan groups depend on the MCU (checked at build time). <br> The PIC node is disabled by default and must be enabled by the application overlay. |
| 10  | Ethernet TSN | One TX queue and one RX queue. <br> When the destination address filter is enabled, the table is programmed once at open and is not updated at runtime when the network stack joins or leaves multicast groups. <br> On RH850 U2C, ETND throughput is lower than on RH850 U2B, except for UDP download. Measured with zperf: TCP upload about 33 Mbps, TCP download about 46 Mbps, UDP upload about 46 Mbps (U2B: about 71, 95 and 94 Mbps). |

---------------------------------------------------------------------------------

# Next Release

| Release version    | Release date  | Release Scope                                                                                                                                                                                                                                                                       |
| ----------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Final release | Dec 31 2026 | (Subject to be changed) <br> - Driver: I3C, LIN, Power Management, LVD <br> - Board and device: All device variants <br> - MPU (Memory Protection Unit) and SMP (Symmetric Multiprocessing) |


[Y-RH850-U2A-516PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2a-516pin-pb-t1-v1>
[Y-RH850-U2B-292PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2b-292pin-pb-t1-v1>
[Y-RH850-U2B-468PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2b-468pin-pb-t1-v1>
[Y-RH850-U2C-292PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2c-292pin-pb-t1-v1>
[Y-RH850-U2A-144PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2a-144pin-pb-t1-v1>
[Y-RH850-U2A-156PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2a-156pin-pb-t1-v1>
[Y-RH850-U2A-176PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2a-176pin-pb-t1-v1>
[Y-RH850-U2A-292PIN-PB-T1-V2 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2a-292pin-pb-t1-v2>
[Y-RH850-U2A-373PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2a-373pin-pb-t1-v1>
[Y-RH850-U2B-373PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2b-373pin-pb-t1-v1>
[Y-RH850-U2C-100PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2c-100pin-pb-t1-v1>
[Y-RH850-U2C-144PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2c-144pin-pb-t1-v1>
[Y-ASK-RH850U2A link]: <https://www.renesas.com/en/design-resources/boards-kits/y-ask-rh850u2a>
[Y-ASK-RH850U2B link]: <https://www.renesas.com/en/design-resources/boards-kits/y-ask-rh850u2b>
[Y-ASK-RH850U2C link]: <https://www.renesas.com/en/design-resources/boards-kits/y-ask-rh850u2c>
[Y-RH850-X2x-MB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-x2x-mb-t1-v1>


[wip_rh850 branch]: <https://github.com/renesas/zephyr/tree/wip_rh850>
[wip_rh850 HAL branch]: <https://github.com/renesas/hal_renesas/tree/wip_rh850>

[RH850-U2A-516PIN-HW connection]: <https://github.com/renesas/zephyr/wiki/RH850‐U2A‐516PIN-Sample-and-Demo-hardware-configuration>
[RH850-U2B-292PIN-HW connection]: <https://github.com/renesas/zephyr/wiki/RH850‐U2B‐292PIN-Sample-and-Demo-hardware-configuration>
[RH850-U2B-468PIN-HW connection]: <https://github.com/renesas/zephyr/wiki/RH850‐U2B‐468PIN-Sample-and-Demo-hardware-configuration>
[RH850-U2C-292PIN-HW connection]: <https://github.com/renesas/zephyr/wiki/RH850‐U2C‐292PIN-Sample-and-Demo-hardware-configuration>


[CRC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/crc.html>
[GPIO]: <https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html>
[UART]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[SPI]: <https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html>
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
[PSI5]: <https://docs.zephyrproject.org/latest/hardware/peripherals/psi5.html>
[SENT]: <https://docs.zephyrproject.org/latest/hardware/peripherals/sent.html>
