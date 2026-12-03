The following content in this page describes current Zephyr support status for Renesas RZ MPU family, for detail about RZ MPU, please visit [RZ 32 & 64-Bit Microprocessors (MPUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rz-mpus)

## Table of contents

* [List of supported RZ devices on Zephyr](#List-of-supported-RZ-devices-on-Zephyr)
* [HWIP support status](#HWIP-support-status)

## List of supported RZ devices on Zephyr

| Device name | Status | Samples and demo Hardware connection|
| ----------- | ------ | ---------------- |
| [RZ/A3UL-SMARC][RZ/A3UL-SMARC Renesas] | Available on Zephyr main repository <br> [RZ/A3UL-SMARC Zephyr documentation][RZ/A3UL-SMARC Zephyr] | [RZ/A3UL-SMARC Sample and Demo hardware configuration][RZ/A3UL-SMARC HW connection] |
| [RZ/A3M-EK][RZ/A3M-EK Renesas] | Available on Zephyr main repository <br> [RZ/A3M-EK Zephyr documentation][RZ/A3M-EK Zephyr] | [RZ/A3M-EK Sample and Demo hardware configuration][RZ/A3M-EK HW connection] |
| [RZ/A2M-EVK][RZ/A2M-EVK Renesas] | Available on Zephyr main repository <br> [RZ/A2M-EVK Zephyr documentation][RZ/A2M-EVK Zephyr] | [RZ/A2M-EVK Sample and Demo hardware configuration][RZ/A2M-EVK HW connection] |
| [RZ/G3S-SMARC][RZ/G3S-SMARC Renesas] | Available on Zephyr main repository <br> [RZ/G3S-SMARC Zephyr documentation][RZ/G3S-SMARC Zephyr] | [RZ/G3S-SMARC Sample and Demo hardware configuration][RZ/G3S-SMARC HW connection] |
| [RZ/G2L-SMARC][RZ/G2L-SMARC Renesas] | Available on Zephyr main repository <br> [RZ/G2L-SMARC Zephyr documentation][RZ/G2L-SMARC Zephyr] | [RZ/G2L-SMARC Sample and Demo hardware configuration][RZ/G2L-SMARC HW connection] |
| [RZ/G2LC-SMARC][RZ/G2LC-SMARC Renesas] | Available on Zephyr main repository <br> [RZ/G2LC-SMARC Zephyr documentation][RZ/G2LC-SMARC Zephyr] | [RZ/G2LC-SMARC Sample and Demo hardware configuration][RZ/G2LC-SMARC HW connection] |
| [RZ/G2UL-SMARC][RZ/G2UL-SMARC Renesas] | Available on Zephyr main repository <br> [RZ/G2UL-SMARC Zephyr documentation][RZ/G2UL-SMARC Zephyr] | [RZ/G2UL-SMARC Sample and Demo hardware configuration][RZ/G2UL-SMARC HW connection] |
| [RZ/N2H-EVB][RZ/N2H-EVB Renesas] | Available on Zephyr main repository <br> [RZ/N2H-EVB Zephyr documentation][RZ/N2H-EVB Zephyr] | [RZ/N2H-EVB Sample and Demo hardware configuration][RZ/N2H-EVB HW connection] |
| [RZ/N2L-RSK][RZ/N2L-RSK Renesas] | Available on Zephyr main repository <br> [RZ/N2L-RSK Zephyr documentation][RZ/N2L-RSK Zephyr] | [RZ/N2L-RSK Sample and Demo hardware configuration][RZ/N2L-RSK HW connection] |
| [RZ/T2H-EVB][RZ/T2H-EVB Renesas] | Available on Zephyr main repository <br> [RZ/T2H-EVB Zephyr documentation][RZ/T2H-EVB Zephyr] | [RZ/T2H-EVB Sample and Demo hardware configuration][RZ/T2H-EVB HW connection] |
| [RZ/T2L-RSK][RZ/T2L-RSK Renesas] | Available on Zephyr main repository <br> [RZ/T2L-RSK Zephyr documentation][RZ/T2L-RSK Zephyr] | [RZ/T2L-RSK Sample and Demo hardware configuration][RZ/T2L-RSK HW connection] |
| [RZ/T2M-RSK][RZ/T2M-RSK Renesas] | Available on Zephyr main repository <br> [RZ/T2M-RSK Zephyr documentation][RZ/T2M-RSK Zephyr] | [RZ/T2M-RSK Sample and Demo hardware configuration][RZ/T2M-RSK HW connection] |
| [RZ/V2H-EVK][RZ/V2H-EVK Renesas] | Available on Zephyr main repository <br> [RZ/V2H-EVK Zephyr documentation][RZ/V2H-EVK Zephyr] | [RZ/V2H-EVK Sample and Demo hardware configuration][RZ/V2H-EVK HW connection] |
| [RZ/V2L-SMARC][RZ/V2L-SMARC Renesas] | Available on Zephyr main repository <br> [RZ/V2L-SMARC Zephyr documentation][RZ/V2L-SMARC Zephyr] | [RZ/V2L-SMARC Sample and Demo hardware configuration][RZ/V2L-SMARC HW connection] |
| [RZ/V2N-EVK][RZ/V2N-EVK Renesas] | Available on Zephyr main repository <br> [RZ/V2N-EVK Zephyr documentation][RZ/V2N-EVK Zephyr] | [RZ/V2N-EVK Sample and Demo hardware configuration][RZ/V2N-EVK HW connection] |

## HWIP support status:

* RZ/A2x (CA9): RZ/A2M
* RZ/A3x (CA55): RZ/A3UL, RZ/A3M
* RZ/G2x (Sub-core CM33): RZ/G2L, RZ/G2LC, RZ/G2UL
* RZ/G3x (Sub-core CM33): RZ/G3S
* RZ/V2x (Sub-core CM33, CR8): RZ/V2L, RZ/V2H
* RZ/T2x (CR52): RZ/T2L, RZ/T2M, RZ/T2H
* RZ/N2x (CR52): RZ/N2L, RZ/N2H

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ | 
| I/O Ports | [GPIO][GPIO] <br> [Pinctrl][Pinctrl] | *Available* | All available devices |
| SCI (UART) | [UART][UART]| *Available* | RZ/T2x, RZ/N2x |
| SCI (Simple I2C) | [I2C (Master)][I2C] | Planning | RZ/V2N, RZ/V2H, RZ/T2x, RZ/N2x |
| SCI (Simple SPI) | [SPI][SPI] | Planning | RZ/V2N, RZ/V2H, RZ/T2x, RZ/N2x |
| SCI_B (UART) | [UART][UART] | Planning | RZ/A2x |
| SCI_B (Simple I2C) | [I2C (Master)][I2C] | Planning | RZ/V2N, RZ/V2H |
| SCI_B (Simple SPI) | [SPI][SPI] | Planning | RZ/V2N, RZ/V2H |
| SCIF | [UART][UART]| *Available*| RZ/A3x, RZ/A2M, RZ/G3S, RZ/G2x, RZ/V2x |
| RSPI | [SPI][SPI] | *Available* <br> Planning | RZ/G3S <br> RZ/A2x, RZ/A3UL, RZ/G2x, RZ/V2x, RZ/N2x, RZ/T2x | 
| RIIC | [I2C (Master)][I2C] | *Available* | RZ/G3S, RZ/A2x, RZ/A3x, RZ/G2x, RZ/V2x, RZ/N2x (Except RZ/N2H), RZ/T2x (Except RZ/T2H) |
| CANFD | [CAN][CAN] | *Available* <br> Planning | RZ/G3S <br> RZ/A2x, RZ/A3x, RZ/G2x, RZ/V2x, RZ/N2x, RZ/T2x |
| QSPI | [Flash][Flash] | *Available* <br> Planning | RZ/A2x, RZ/A3UL, RZ/N2L, RZ/T2x (Except RZ/T2H) <br> RZ/A3M |
| GTM | [Counter][Counter] | *Available* <br> Planning | RZ/G3S, RZ/A2x, RZ/A3UL, RZ/G2x, RZ/V2x <br> RZ/A3M |
| GTM | [System Timer][System Timer] | *Available* <br> Planning | RZ/G3S, RZ/A2x, RZ/A3x, RZ/G2x, RZ/V2x <br> RZ/A3M |
| CMTW | [Counter][Counter] | *Available* | RZ/N2x (Except RZ/N2H), RZ/T2x (Except RZ/T2H) |
| CPG | [Clock Control][Clock Control] | *Available* <br> Planning | RZ/G3S, RZ/A2x, RZ/A3UL <br> RZ/G2x, RZ/V2x |
| CGC | [Clock Control][Clock Control] | *Available*| RZ/T2x (Except RZ/T2H), RZ/N2x (Except RZ/N2H) |
| DMA | [DMA][DMA] | *Available* <br> Planning | RZ/G3S <br> RZ/A2x, RZ/A3UL, RZ/G2x, RZ/V2x, RZ/N2x, RZ/T2x |
| ADC12 | [ADC][ADC] | *Available* | RZ/G3S, RZ/A2x, RZ/A3UL, RZ/G2x, RZ/V2x, RZ/N2x (except RZ/N2H), RZ/T2x (except RZ/T2H) |
| GPT | [PWM][PWM] | *Available* | RZ/G3S, RZ/G2x, RZ/V2x, RZ/N2x (except RZ/N2H), RZ/T2x (except RZ/T2H) |
| MTU3 | [PWM][PWM] | *Available*| RZ/A3UL |
| MHU | [MBOX][MBOX] | *Available* <br> Planning | RZ/G3S, RZ/G2x <br> RZ/V2x |
| USB | [USB][USB] | Planning | RZ/A2x, RZ/A3x, RZ/N2x, RZ/T2x |
| ETHERC | [Ethernet][Ethernet] | Planning | RZ/A2x |
| E-MAC | [Ethernet][Ethernet] | Planning | RZ/A3UL |
| GMAC | [Ethernet][Ethernet] | Planning | RZ/N2x, RZ/T2x |
| SSIF-2 | [I2S][I2S] | Planning | RZ/A2x, RZ/A3x |
| RTC | [RTC][RTC] | Planning | RZ/N2x, RZ/T2x |
| WDT | [Watchdog][Watchdog] | Planning | RZ/A2x, RZ/A3x, RZ/G3S, RZ/G2x, RZ/V2x, RZ/N2x, RZ/T2x |

## WIP integration branch information

| Branch name | Information |
| ------ | ------ |
| [wip_rz](https://github.com/renesas/zephyr/tree/wip_rz) | Work in progress for RZ platforms. Contain latest supports for RZ platforms. It included modules under review in Pull Request (PR). |

For ongoing PR on Zephyr upstream activity regarding Renesas RZ MPU series on Zephyr, please visit: https://github.com/zephyrproject-rtos/zephyr/labels/platforms%3A%20Renesas%20RZ

[RZ/V2H-EVK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-v2h-evk>
[RZ/V2H-EVK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzv2h_evk/doc/index.html>
[RZ/V2H-EVK HW connection]: <https://github.com/renesas/zephyr/wiki/RZV2H%E2%80%90EVK-Sample-and-Demo-hardware-configuration>
[RZ/V2N-EVK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-v2n-evk>
[RZ/V2N-EVK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzv2n_evk/doc/index.html>
[RZ/V2N-EVK HW connection]: <https://github.com/renesas/zephyr/wiki/RZV2N%E2%80%90EVK-Sample-and-Demo-hardware-configuration>
[RZ/V2L-SMARC Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-v2l-evkit>
[RZ/V2L-SMARC Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzv2l_smarc/doc/index.html>
[RZ/V2L-SMARC HW connection]: <https://github.com/renesas/zephyr/wiki/RZV2L%E2%80%90SMARC-Sample-and-Demo-hardware-configuration>
[RZ/N2L-RSK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-n2l-rsk>
[RZ/N2L-RSK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzn2l_rsk/doc/index.html>
[RZ/N2L-RSK HW connection]: <https://github.com/renesas/zephyr/wiki/RZN2L%E2%80%90RSK-Sample-and-Demo-hardware-configuration>
[RZ/N2H-EVB Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-n2h-evkit>
[RZ/N2H-EVB Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzn2h_evb/doc/index.html>
[RZ/N2H-EVB HW connection]: <https://github.com/renesas/zephyr/wiki/RZN2H%E2%80%90EVB-Sample-and-Demo-hardware-configuration>
[RZ/T2M-RSK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-t2m-rsk>
[RZ/T2M-RSK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzt2m_rsk/doc/index.html>
[RZ/T2M-RSK HW connection]: <https://github.com/renesas/zephyr/wiki/RZT2M%E2%80%90RSK-Sample-and-Demo-hardware-configuration>
[RZ/T2L-RSK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-t2l-rsk>
[RZ/T2L-RSK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzt2l_rsk/doc/index.html>
[RZ/T2L-RSK HW connection]: <https://github.com/renesas/zephyr/wiki/RZT2L%E2%80%90RSK-Sample-and-Demo-hardware-configuration>
[RZ/T2H-EVB Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-t2h-evkit>
[RZ/T2H-EVB Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzt2h_evb/doc/index.html>
[RZ/T2H-EVB HW connection]: <https://github.com/renesas/zephyr/wiki/RZT2H%E2%80%90EVB-Sample-and-Demo-hardware-configuration>
[RZ/G3S-SMARC Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-g3s-evkit>
[RZ/G3S-SMARC Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzg3s_smarc/doc/index.html>
[RZ/G3S-SMARC HW connection]: <https://github.com/renesas/zephyr/wiki/RZG3S%E2%80%90SMARC-Sample-and-Demo-hardware-configuration>
[RZ/G2L-SMARC Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-g2l-evkit>
[RZ/G2L-SMARC Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzg2l_smarc/doc/index.html>
[RZ/G2L-SMARC HW connection]: <https://github.com/renesas/zephyr/wiki/RZG2L%E2%80%90SMARC-Sample-and-Demo-hardware-configuration>
[RZ/G2LC-SMARC Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-g2lc-evkit>
[RZ/G2LC-SMARC Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzg2lc_smarc/doc/index.html>
[RZ/G2LC-SMARC HW connection]: <https://github.com/renesas/zephyr/wiki/RZG2LC%E2%80%90SMARC-Sample-and-Demo-hardware-configuration>
[RZ/G2UL-SMARC Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-g2ul-evkit>
[RZ/G2UL-SMARC Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rzg2ul_smarc/doc/index.html>
[RZ/G2UL-SMARC HW connection]: <https://github.com/renesas/zephyr/wiki/RZG2UL%E2%80%90SMARC-Sample-and-Demo-hardware-configuration>
[RZ/A3UL-SMARC Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-a3ul-evkit>
[RZ/A3UL-SMARC Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rza3ul_smarc/doc/index.html>
[RZ/A3UL-SMARC HW connection]: <https://github.com/renesas/zephyr/wiki/RZA3UL%E2%80%90SMARC-Sample-and-Demo-hardware-configuration>
[RZ/A2M-EVK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/rz-a2m-evkit>
[RZ/A2M-EVK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rza2m_evk/doc/index.html>
[RZ/A2M-EVK HW connection]: <https://github.com/renesas/zephyr/wiki/RZA2M%E2%80%90EVK-Sample-and-Demo-hardware-configuration>
[RZ/A3M-EK Zephyr]: <https://docs.zephyrproject.org/latest/boards/renesas/rza3m_ek/doc/index.html>
[RZ/A3M-EK Renesas]: <https://www.renesas.com/en/design-resources/boards-kits/ek-rz-a3m>
[RZ/A3M-EK HW connection]: <https://github.com/renesas/zephyr/wiki/RZA3M%E2%80%90EK-Sample-and-Demo-hardware-configuration>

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