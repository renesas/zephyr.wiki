The following content in this page describes current Zephyr support status for Renesas RH850 Automotive MCU family, for detail about RH850 MCUs, please visit [RH850 Automotive Microcontrollers (MCUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rh850-automotive-mcus)

## Table of contents

* [List of supported RH850 devices on Zephyr](#list-of-supported-rh850-devices-on-zephyr)
* [HWIP support status](#hwip-support-status)

## List of supported RH850 devices on Zephyr

| Board name | Status | Samples and demo Hardware connection|
| ----------- | ------ | ---------------- |
| [Y-RH850-U2B-292PIN-PB-T1-V1][Y-RH850-U2B-292PIN-PB-T1-V1 link] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2B-292PIN Sample and Demo hardware configuration][RH850-U2B-292PIN-HW connection] |
| [Y-RH850-U2B-468PIN-PB-T1-V1][Y-RH850-U2B-468PIN-PB-T1-V1 link] | Available on Renesas [wip_rh850][wip_rh850 branch] branch | [ RH850-U2B-468PIN Sample and Demo hardware configuration][RH850-U2B-468PIN-HW connection] |

## HWIP support status:

* RH850/U2B10 (G4MH): 292, 468 pins variant

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports | [Pinctrl][Pinctrl] | *Planning for Zephyr v4.5* | All available devices |
| RLIN3 (UART) | [UART][UART]| *Planning for Zephyr v4.5* | All available devices |
| OSTM | [System Timer][System Timer] | *Planning for Zephyr v4.5* | All available devices |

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