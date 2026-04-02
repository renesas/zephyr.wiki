The following content in this page describes current Zephyr support status for Renesas RH850 Automotive MCU family, for detail about RH850 MCUs, please visit [RH850 Automotive Microcontrollers (MCUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rh850-automotive-mcus)

## Table of contents

- [Table of contents](#table-of-contents)
- [List of supported RH850 devices on Zephyr](#list-of-supported-rh850-devices-on-zephyr)
- [HWIP support status:](#hwip-support-status)
- [Build and Flash guideline](#build-and-flash-guideline)
- [WIP integration branch information](#wip-integration-branch-information)

## List of supported RH850 devices on Zephyr

| Board name | Status | Samples and demo Hardware connection|
| ----------- | ------ | ---------------- |
| [Y-RH850-U2B-292PIN-PB-T1-V1][Y-RH850-U2B-292PIN-PB-T1-V1 link] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2B-292PIN Sample and Demo hardware configuration][RH850-U2B-292PIN-HW connection] |
| [Y-RH850-U2B-468PIN-PB-T1-V1][Y-RH850-U2B-468PIN-PB-T1-V1 link] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2B-468PIN Sample and Demo hardware configuration][RH850-U2B-468PIN-HW connection] |

## HWIP support status:

* RH850/U2B10 (G4MH): 292, 468 pins variant

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports | [Pinctrl][Pinctrl] | Available on Renesas [wip_rh850][wip_rh850 branch] branch, *planning for Zephyr v4.5* | All available devices |
| RLIN3 (UART) | [UART][UART]| Available on Renesas [wip_rh850][wip_rh850 branch] branch, *planning for Zephyr v4.5* | All available devices |
| OSTM | [System Timer][System Timer] | Available on Renesas [wip_rh850][wip_rh850 branch] branch, *planning for Zephyr v4.5* | All available devices |

## Build and Flash guideline

For required tool and environment setup to develop Zephyr, please check: [Getting started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

Currently RH850 arch hasn't support on Zephyr SDK yet, so we need to setup IAR RH850 toolchain.

Following step are required for build and flashing Zephyr binary image to RH850 board.

**Software preparation:**
- Download and install a release v3.20.1 or newer of IAR toolchain for RH850: https://www.iar.com/embedded-development-tools
- Download and install Renesas Flash Programmer: https://www.renesas.com/en/software-tool/renesas-flash-programmer-programming-gui

**NOTE:** Please make sure that the installed software are added into environment PATH

**Build environment setup:**

- Set Zephyr toolchain variant to IAR: `$ export ZEPHYR_TOOLCHAIN_VARIANT=iar`

- Export IAR toolchain PATH for Zephyr build system:   `$ export IAR_TOOLCHAIN_PATH=<path/to/your/rh850>`

  e.g

  `$ export IAR_TOOLCHAIN_PATH=/opt/toolchains/IAR/ewrh850-3.20.1/bin/rh850`

**Build command:**
  `$ west build -b pb_rh850u2b_292pin -p always samples/hello_world`

**Flash command:**
  `$ west flash`

## WIP integration branch information

| Branch name | Information |
| ------ | ------ |
| [wip_rh850][wip_rh850 branch] | Work in progress for RH850 platforms. Contain latest supports for RH850 platforms. It included modules under review in Pull Request (PR).|


[Y-RH850-U2B-292PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2b-292pin-pb-t1-v1>
[Y-RH850-U2B-468PIN-PB-T1-V1 link]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2b-468pin-pb-t1-v1>
[wip_rh850 branch]: <https://github.com/renesas/zephyr/tree/wip_rh850>
[RH850-U2B-292PIN-HW connection]: <https://github.com/renesas/zephyr/wiki/RH850‐U2B‐292PIN-Sample-and-Demo-hardware-configuration>
[RH850-U2B-468PIN-HW connection]: <https://github.com/renesas/zephyr/wiki/RH850‐U2B‐468PIN-Sample-and-Demo-hardware-configuration>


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