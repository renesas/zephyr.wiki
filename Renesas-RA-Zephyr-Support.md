The following content in this page describe current Zephyr support status for Renesas RA MCU family, for detail about RA MCU, please visit [RA Series 32-bit MCUs with Arm Cortex-M Core](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus)

## Table of contents

- [Table of contents](#table-of-contents)
- [List of supported RA devices on Zephyr](#list-of-supported-ra-devices-on-zephyr)
- [HWIP support status](#hwip-support-status)
- [Build and Flash guideline](#build-and-flash-guideline)
- [WIP integration branch information](#wip-integration-branch-information)
- [Special sample application](#special-sample-application)

## List of supported RA devices on Zephyr

| Device name | Status | Samples and demo Hardware connection|
| ----------- | ------ | ---------------- |
| [EK-RA8M2](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8m2) | Available on Zephyr main repository <br> [EK-RA8M2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra8m2/doc/index.html)| [EK-RA8M2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA8M2-Sample-and-Demo-Hardware-configuration) |
| [EK-RA8D2](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8d2) | Available on Zephyr main repository <br> [EK-RA8D2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra8d2/doc/index.html)| [EK-RA8D2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA8D2-Sample-and-Demo-Hardware-configuration) |
| [MCK-RA8T2](https://www.renesas.com/en/design-resources/boards-kits/mck-ra8t2) | Available on Zephyr main repository <br> [MCK-RA8T2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/mck_ra8t2/doc/index.html)| [MCK-RA8T2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/MCK%E2%80%90RA8T2-Sample-and-Demo-Hardware-configuration) |
| [EK-RA8P1](https://www.renesas.com/en/design-resources/boards-kits/ek-ra8p1) | Available on Zephyr main repository <br> [EK-RA8P1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra8p1/doc/index.html)| [EK-RA8P1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA8P1-Sample-and-Demo-Hardware-configuration) |
| [EK-RA8M1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra8m1-evaluation-kit-ra8m1-mcu-group) | Available on Zephyr main repository <br> [EK-RA8M1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra8m1/doc/index.html)| [EK-RA8M1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA8M1-Sample-and-Demo-Hardware-configuration) |
| [EK-RA8D1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra8d1-evaluation-kit-ra8d1-mcu-group) | Available on Zephyr main repository <br> [MCK-RA8T1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra8d1/doc/index.html) | [EK-RA8D1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA8D1-Sample-and-Demo-Hardware-configuration) |
| [MCK-RA8T1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/rtk0ema5k0s00020bj-mck-ra8t1-renesas-flexible-motor-control-kit-ra8t1-mcu-group) | Available on Zephyr main repository <br>  [MCK-RA8T1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/mck_ra8t1/doc/index.html) | [MCK-RA8T1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/MCK‐RA8T1-Sample-and-Demo-hardware-configuration) |
| [EK-RA6M5](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m5-evaluation-kit-ra6m5-mcu-group) | Available on Zephyr main repository <br>  [EK-RA6M5 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra6m5/doc/index.html) | [EK-RA6M5 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA6M5-Sample-and-Demo-Hardware-configuration) |
| [EK-RA6M4](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m4-evaluation-kit-ra6m4-mcu-group) | Available on Zephyr main repository <br> [EK-RA6M4 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra6m4/doc/index.html) | [EK-RA6M4 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA6M4-Sample-and-Demo-Hardware-configuration) |
| [EK-RA6M3](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m3-evaluation-kit-ra6m3-mcu-group) | Available on Zephyr main repository <br> [EK-RA6M3 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra6m3/doc/index.html) | [EK-RA6M3 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA6M3-Sample-and-Demo-Hardware-configuration) |
| [EK-RA6M2](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m2-evaluation-kit-ra6m2-mcu-group) | Available on Zephyr main repository <br> [EK-RA6M2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra6m2/doc/index.html) | [EK-RA6M2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA6M2-Sample-and-Demo-Hardware-configuration) |
| [EK-RA6E2](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6e2-evaluation-kit-ra6e2-mcu-group) | Available on Zephyr main repository <br> [EK-RA6E2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra6e2/doc/index.html) | [EK-RA6E2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA6E2-Sample-and-Demo-Hardware-configuration) |
| [FPB-RA6E2](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/fpb-ra6e2-fast-prototyping-board-ra6e2-mcu-group)| Available on Zephyr main repository <br> [FPB-RA6E2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_ra6e2/doc/index.html)| [FPB-RA6E2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/FPB%E2%80%90RA6E2-Sample-and-Demo-Hardware-configuration) |
| [EK-RA6M1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra6m1-32-bit-microcontrollers-120mhz-optimized-entry-point-ra6-series) | Available on Zephyr main repository <br> [EK-RA6M1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra6m1/doc/index.html)| [EK-RA6M1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA6M1-Sample-and-Demo-Hardware-configuration) |
| [FPB-RA6E1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/fpb-ra6e1-fast-prototyping-board-ra6e1-mcu-group)| Available on Zephyr main repository <br> [FPB-RA6E1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_ra6e1/doc/index.html)| [FPB-RA6E1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/FPB%E2%80%90RA6E1-Sample-and-Demo-Hardware-configuration) |
| [EK-RA4M3](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4m3-evaluation-kit-ra4m3-mcu-group) | Available on Zephyr main repository <br> [EK-RA4M3 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4m3/doc/index.html) | [EK-RA4M3 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA4M3-Sample-and-Demo-hardware-configuration) |
| [EK-RA4M2](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4m2-evaluation-kit-ra4m2-mcu-group) | Available on Zephyr main repository <br> [EK-RA4M2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4m2/doc/index.html) | [EK-RA4M2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA4M2-Sample-and-Demo-hardware-configuration) |
| [EK-RA4E2](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4e2-evaluation-kit-ra4e2-mcu-group) | Available on Zephyr main repository <br> [EK-RA4E2 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4e2/doc/index.html) | [EK-RA4E2 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA4E2-Sample-and-Demo-hardware-configuration) |
| [EK-RA4M1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4m1-evaluation-kit-ra4m1-mcu-group) | Available on Zephyr main repository <br> [EK-RA4M1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4m1/doc/index.html) | [EK-RA4M1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA4M1-Sample-and-Demo-hardware-configuration) |
| [EK-RA4L1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4l1-evaluation-kit-ra4l1-mcu-group) | Available on Zephyr main repository <br> [EK-RA4L1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4l1/doc/index.html) | [EK-RA4L1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA4L1-Sample-and-Demo-hardware-configuration) |
| [FPB-RA4E1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/fpb-ra4e1-fast-prototyping-board-ra4e1-mcu-group) | Available on Zephyr main repository <br> [FPB-RA4E1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_ra4e1/doc/index.html)| [FPB-RA4E1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/FPB%E2%80%90RA4E1-Sample-and-Demo-hardware-configuration) |
| [Voice-RA4E1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/tw001-vuia4e1pocz-ra4e1-voice-user-demonstration-kit) | Available on Zephyr main repository <br> [Voice RA4E1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/voice_ra4e1/doc/index.html) | [Voice RA4E1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/Voice%E2%80%90RA4E1-Sample-and-Demo-hardware-configuration) |
| [MCK-RA4T1](https://www.renesas.com/en/design-resources/boards-kits/mck-ra4t1) | PR in progress [#99043](https://github.com/zephyrproject-rtos/zephyr/pull/99043) | [MCK-RA4T1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/MCK-RA4T1-Sample-and-Demo-hardware-configuration) |
| [EK-RA4W1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4w1-evaluation-kit-ra4w1-mcu-group) | Available on Zephyr main repository <br> [EK-RA4W1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4w1/doc/index.html) | [EK-RA4W1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA4W1-Sample-and-Demo-hardware-configuration) |
| [EK-RA4C1](https://www.renesas.com/en/design-resources/boards-kits/ek-ra4c1) | Available on Zephyr main repository <br> [EK-RA4C1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra4c1/doc/index.html) | [EK-RA4C1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK_RA4C1-Sample-and-Demo-Hardware-configuration) |
| [EK-RA2A1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra2a1-evaluation-kit-ra2a1-mcu-group) | Available on Zephyr main repository <br> [EK-RA2A1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra2a1/doc/index.html) | [EK-RA2A1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA2A1-Sample-and-Demo-hardware-configuration) |
| [EK-RA2L1](https://www.renesas.com/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra2l1-evaluation-kit-ra2l1-mcu-group) | Available on Zephyr main repository <br> [EK-RA2L1 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_ra2l1/doc/index.html) | [EK-RA2L1 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RA2L1-Sample-and-Demo-hardware-configuration) |


## HWIP support status

Board Macros used in following table:

- RA8x1: EK-RA8M1, EK-RA8D1, MCK-RA8T1.

- RA6 (CM4): EK-RA6M1, EK-RA6M2, EK-RA6M3, FPB-RA6E1, FPB-RA6E2, EK-RA6E2.

- RA6 (CM33): EK-RA6M4, EK-RA6M5.

- RA4 (CM4): EK-RA4M1, EK-RA4W1

- RA4 (CM33): EK-RA4E2, FPB-RA4E1, Voice-RA4E1, EK-RA4M2, EK-RA4M3, EK-RA4L1

- RA2: EK-RA2A1, EK-RA2L1.


|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports| [GPIO](https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html)| *Available*| All available devices |
| SCI (UART)| [UART](https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html)| *Available*| RA6 (CM33), RA4 (CM4), RA4 (CM33), RA2 |
| SCI (Simple I2C)| [I2C (Master)](https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html#i2c-api)| Planning | - |
| SCI (Simple SPI)| [SPI](https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html)| Planning for v4.3 | RA6 (CM4), RA6 (CM33), RA4 (CM4), RA4 (CM33), RA2 |
| SCI_B (UART)| [UART](https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html) | *Available* | RA8x1, EK-RA8P1 |
| SCI_B (Simple I2C)| [I2C (Master)](https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html#i2c-api)| *Available* | RA8x1, EK-RA8P1 |
| SCI_B (Simple SPI)| [SPI](https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html)| Planning for v4.3 | RA8x1, EK-RA8P1 |
| RSPI| [SPI](https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html)| *Available* | RA6 (CM33), RA6 (CM4), RA4 (CM4), RA4 (CM33), RA2 |
| RSPI_B | [SPI](https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html)| *Available* | RA8x1, EK-RA8P1 |
| RIIC | [I2C (Master)](https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html#i2c-api)| *Available* | RA8x1, RA6 (CM33), RA4 (CM4), RA4 (CM23), EK-RA2A1, EK-RA8P1 |
| CANFD| [CAN](https://docs.zephyrproject.org/latest/hardware/peripherals/can/index.html)| *Available* | RA8x1, EK-RA4E2, FPB-RA6E2, EK-RA6E2 |
| Flash HP | [Flash](https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html)| *Available* | RA8x1, RA6 (CM33), EK-RA4E2, FPB-RA4E1, Voice-RA4E1, EK-RA4M2, EK-RA4M3 |
| Flash LP | [Flash](https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html)| PR in progress [#89471](https://github.com/zephyrproject-rtos/zephyr/pull/89471) | EK-RA4M1, EK-RA4W1, EK-RA2A1, EK-RA2L1 |
| ULPT| [System Timer](https://docs.zephyrproject.org/latest/doxygen/html/group__clock__apis.html)| *Available* | RA8x1, EK-RA8P1 |
| LPM | [System Power Management](https://docs.zephyrproject.org/latest/services/pm/index.html)| *Available* | RA8x1, EK-RA8P1 |
| CGC| [Clock control](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html)| *Available* | All available devices |
| DTC| -| *Available* | All available devices |
| RSIP-E51A| [TRNG (Entropy)](https://docs.zephyrproject.org/latest/services/crypto/random/index.html)| *Available* | RA8x1 |
| SCE5 | [TRNG (Entropy)](https://docs.zephyrproject.org/latest/services/crypto/random/index.html)| *Available* | EK-RA4M1, EK-RA4W1 |
| SCE7 | [TRNG (Entropy)](https://docs.zephyrproject.org/latest/services/crypto/random/index.html)| *Available* | EK-RA6M3, EK-RA6M2, EK-RA6M1|
| SCE9 | [TRNG (Entropy)](https://docs.zephyrproject.org/latest/services/crypto/random/index.html)| *Available* | EK-RA6M5, EK-RA6M4, FPB-RA6E1, EK-RA4M3, EK-RA4M2, FPB-RA4E1, Voice-RA4E1 |
| TRNG| [TRNG (Entropy)](https://docs.zephyrproject.org/latest/services/crypto/random/index.html)| *Available* | FPB-RA6E2, EK-RA6E2, EK-RA4E2 |
| OSPI | [Flash (OSPI)](https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html)| *Available* | EK-RA8M1, EK-RA8D1 |
| QSPI | [Flash (QSPI)](https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html)| PR in progress [#78959](https://github.com/zephyrproject-rtos/zephyr/pull/78959) | EK-RA6M3, EK-RA6M4, EK-RA6M5, EK-RA6E2 |
| SDHI | [SDHC](https://docs.zephyrproject.org/latest/hardware/peripherals/sdhc.html)| *Available* | RA8x1, EK-RA8P1 |
| ADC12 | [ADC](https://docs.zephyrproject.org/latest/hardware/peripherals/adc.html)| *Available* | RA8x1, RA6 (CM33), RA4 (CM4), RA4 (CM33) |
| GPT | [PWM](https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html)| *Available* | All available devices |
| AGT | [Counter](https://docs.zephyrproject.org/latest/hardware/peripherals/counter.html)| *Available* | All available devices |
| USB HS (device) | [USB device next](https://docs.zephyrproject.org/latest/connectivity/usb/device_next/usb_device.html) | *Available* | RA8x1, RA6 (CM33), EK-RA6M3 |
| USB HS (host) | [USB host next](https://docs.zephyrproject.org/latest/connectivity/usb/host/api/index.html)| PR in progress [#82730](https://github.com/zephyrproject-rtos/zephyr/pull/82730) | RA8x1 |
| USB FS (device) | [USB device next](https://docs.zephyrproject.org/latest/connectivity/usb/host/api/index.html)| *Available* | RA8x1, RA6 (CM33), RA4 (CM4), RA4 (CM33) |
| USB FS (host) | [USB host next](https://docs.zephyrproject.org/latest/connectivity/usb/host/api/index.html)| Planning | RA8x1 |
| MIPI-DSI| [MIPI-DSI](https://docs.zephyrproject.org/latest/hardware/peripherals/mipi_dsi.html)| *Available* | EK-RA8D1 |
| GLCDC | [Display](https://docs.zephyrproject.org/latest/samples/subsys/display/display.html)| *Available* | EK-RA8D1, EK-RA8P1 |
| ETHERC <br> EDMAC | [Ethernet](https://docs.zephyrproject.org/latest/connectivity/networking/api/ethernet.html)| *Available* | RA8x1, EK-RA6M3 |
| DAC12 | [DAC](https://docs.zephyrproject.org/latest/hardware/peripherals/dac.html)| *Available* | RA8x1, RA6 (CM33), RA4 (CM4), RA4 (CM33), EK-RA2A1 |
| WDT| [Watchdog](https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html)| *Available* |  All available devices (except EK-RA8P1)  |
| ACMPHS| [ACMPHS](https://docs.zephyrproject.org/latest/build/dts/api/bindings/comparator/renesas,ra-acmphs.html) | *Available* | RA8x1, EK-RA8P1 |
| CRC| [CRC](https://docs.zephyrproject.org/latest/doxygen/html/group__crc.html)| PR in progress [#87557](https://github.com/zephyrproject-rtos/zephyr/pull/87557)| All available devices (except EK-RA8P1) |
| ELC| [ELC](https://docs.zephyrproject.org/latest/doxygen/html/group__renesas__elc__interface.html) | *Available* | All available devices (except EK-RA8P1) |
| SSIE| [I2S](https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html) | *Available* | EK-RA8M1, EK-RA8D1, EK-RA4L1 |
| I3C| [I3C](https://docs.zephyrproject.org/latest/hardware/peripherals/i3c.html) | *Available* | RA8x1, EK-RA4E2, EK-RA4L1 |
| DMAC| [DMA](https://docs.zephyrproject.org/latest/hardware/peripherals/dma.html) | PR in progress [#91115](https://github.com/zephyrproject-rtos/zephyr/pull/91115) | All available devices (except EK-RA8P1) |
| CEU| [Video](https://docs.zephyrproject.org/latest/hardware/peripherals/video.html) | PR in progress [#92146](https://github.com/zephyrproject-rtos/zephyr/pull/92146) | EK-RA8D1 |
| CTSU| [Input]() | PR in progress [#92433](https://github.com/zephyrproject-rtos/zephyr/pull/92433) | EK-RA2A1, RSSK-RA2L1 |



## Build and Flash guideline

For required tool and environment setup to develop Zephyr, please check: [Getting started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

**Build command:**
  `$ west build -b ek-ra8m1 -p always samples/basic/blinky`

**Flash command:**
  `$ west flash`

## WIP integration branch information
### wip_ra
| Branch name | Information |
| ------ | ------ |
| [zephyr: wip_ra](https://github.com/renesas/zephyr/tree/wip_ra) | Work in progress for RA platforms. Includes features not yet upstreamed and changes currently underreview in open Pull Requests.|
| [mcuboot: v2.4.0-zephyr-pqc-port](https://github.com/renesas/mcuboot/tree/v2.4.0-zephyr-pqc-port) | MCUboot v2.4.0 with ML-DSA 87 post-quantum support: bootloadersignature verification (Pure mode, through the PSA Crypto API), `imgtool` ML-DSA 87 signing and key handling, and Zephyr sysbuild integration. |
| [tf-psa-crypto: v1.1.0-zephyr-pqc-port](https://github.com/renesas/tf-psa-crypto/tree/v1.1.0-zephyr-pqc-port) | TF-PSA-Crypto v1.1.0 with ML-DSA 87 added to the PSA CryptoAPI, backed by the mldsa-native driver. MCUboot and Zephyr crypto use it to verify ML-DSA signatures. |
| [mbedtls: 554163f6](https://github.com/zephyrproject-rtos/mbedtls/tree/554163f6f7b2ec71fed9b423e81f2217a8615d29) | The Mbed TLS module stays on the upstream Zephyr fork,pinned to the same commit as Zephyr `main`. No Renesas fork is required. All PSA/PQC crypto goes through TF-PSA-Crypto above. |

**Additions in `wip_ra` compared to Zephyr [main](https://github.com/zephyrproject-rtos/zephyr/):**

| Area | Features |
| --- | --- |
| Low-power | Common LPM-based power management for RA SoCs (RA8x1/RA8x2 migration, RA8 poweroff) and PM support across key RA drivers (ADC, CAN, I2C, SPI, SDHC, counters, GLCDC, MIPI-DSI, USB UDC, WDT, etc.). |
| Wake-up Controller | Renesas RA LPM WUC driver plus test coverage, including 2 new samples located in `samples/boards/renesas/lpm`. |
| Low power timer | ULPT counter driver with RA8 ULPT DT/binding updates and tests. |
| LIN | New LIN controller API, initial RA SCI_B LIN driver support, DT updates, LIN Click shield support, documentation, and samples/tests. |
| USB host | Renesas RA USB host controller (UHC) driver with DT/board enablement and USB shell sample support. |
| Storage/SD | SDHC/SDIO updates (IRQ/card detect, CMD53, in-band interrupts, SDIO interrupt wiring) and RA8M2 SDHC configuration. |
| Flash/Partitions | Migrate RA Flash-HP/Flash-LP partitions and related board DT/tests to `mapped-partition` (align with Zephyr partitioning updates). |
| OSPI | OSPI NOR support for RA8x2 boards, OSPI_B driver refactor with XIP mode, littlefs sample/test, EK-RA8M2 OSPI boot variant, and external flash writer utility sample. |
| Crypto | ML-DSA 87 post-quantum digital signature support across Zephyr and MCUboot (bootloader verification, imgtool signing, crypto tests, and sysbuild integration). |
| RMAC enhancements | VLAN/promiscuous, ESWM port forward, fixed-link handling and bridge sample overlay updates. |
| SoC/tooling | Enable I/D-cache (RA8M1/RA8T1), ARM_MPU enablement (RA8D1), clock-control sys_clk selection fix, `hal_renesas` revision update. |
| ETHERC enhancements | Support network DMA buffer allocation into No-Cache memory and Zero-copy in HAL layer. |
| ADC_B | Renesas ADC_B support for RA8x2 series|


### wip_ra8m2

| Branch name | Information |
  | ------ | ------ |
  | [zephyr: wip_ra8m2](https://github.com/renesas/zephyr/tree/wip_ra8m2) | Work in progress for EK-RA8M2 and EK-RA8P1, based on Zephyr v4.5.0. Adds TrustZone with TF-M, ML-DSA 87 post-quantum secure boot, and the USB host class stack. Includes features not yet upstreamed. |
  | [hal_renesas: wip_ra8m2](https://github.com/renesas/hal_renesas/tree/wip_ra8m2) | Renesas FSP HAL with the RA8M2 / RA8P1 support needed by the TrustZone, OSPI and USB host changes. |
  | [mcuboot: mcuboot_v2.5.0+pqc-branch](https://github.com/renesas/mcuboot/tree/mcuboot_v2.5.0+pqc-branch) | MCUboot v2.5.0 with ML-DSA 87 post-quantum support: bootloader signature verification (Pure mode, through the PSA Crypto API), `imgtool` ML-DSA 87 signing and key handling, multiple verification keys, and Zephyr sysbuild integration. |
  | [tf-psa-crypto: zephyr_tf-psa-crypto-1.1.0+pqc-branch](https://github.com/renesas/tf-psa-crypto/tree/zephyr_tf-psa-crypto-1.1.0+pqc-branch) | TF-PSA-Crypto v1.1.0 with ML-DSA 87 added to the PSA Crypto API, backed by the mldsa-native driver. MCUboot, TF-M and Zephyr crypto use it to verify ML-DSA signatures. |
  | [trusted-firmware-m: zephyr_tf-m_v2.3.0](https://github.com/zephyrproject-rtos/trusted-firmware-m/tree/zephyr_tf-m_v2.3.0) | Upstream Zephyr TF-M v2.3.0. The Renesas RA8M2 / RA8P1 platform port, ML-DSA 87 BL2 support and regression tests are applied as patches from `zephyr/patches.yml` (`west patch apply`). No Renesas fork is required. |
  | [mbedtls: 098e120a](https://github.com/zephyrproject-rtos/mbedtls/tree/098e120afb51877ed814bdc04443890ae12e0642) | The Mbed TLS module stays on the upstream Zephyr fork, pinned to a revision that matches TF-PSA-Crypto 1.1.0. No Renesas fork is required. All PSA/PQC crypto goes through TF-PSA-Crypto above. |

  **Additions in `wip_ra8m2` compared to Zephyr [v4.5.0](https://github.com/zephyrproject-rtos/zephyr/releases/tag/v4.5.0):**

  | Area | Features |
  | --- | --- |
  | TrustZone / TF-M | TF-M support for RA8M2 and RA8P1: TrustZone-M and secure clock enablement, SoC devicetrees restructured for secure/non-secure, secure and NS board variants for CM85 and CM33 on EK-RA8M2 and EK-RA8P1, devicetree partition CMake helpers, and the TF-M platform port applied as `west` patches. |
  | Dual core | CM85 (TF-M, non-secure) and CM33 operation on one device, with the `tfm_dual_core` sample, and the `tfm_dual_core_ospi` sample that starts the CM33 from OSPI flash only after verifying its image. |
  | Crypto / PQC | ML-DSA 87 post-quantum signatures for MCUboot and TF-M BL2 secure boot, sysbuild ML-DSA signature type, TF-M regression configuration for ML-DSA 87, a reduced-RAM option for the ML-DSA driver, and static PSA key slots sized for ML-DSA 87 keys. |
  | OSPI / XIP | `mram_ospi_dispatch` sample: a dispatcher in MRAM verifies a signed (ML-DSA 87) code image in OSPI flash before executing it in place. Supports MCUboot (secure) and TF-M (non-secure) builds on EK-RA8M2 and EK-RA8P1. |
  | USB host | USB host class drivers: CDC ACM, CDC-ECM, HID, MSC (with disk-access glue), DFU, vendor and Billboard. Also BOS descriptor fetch, hub enumeration fixes, HS/FS reset signaling and port speed handling, dynamic host/device role switching for the RA UDC, USB shell commands, a zperf CDC-ECM sample, and EK-RA8M2 test support. |
  | Flash / MRAM | MRAM flash driver takes its size from the MRAM node `reg`. |
  | Tooling | `rfp` runner: `--erase-chip`, `--file`, and shared connection arguments (programs the TrustZone partition data for TF-M builds). `gen_dts_cmake` support for phandle-array properties. |
  | Arch | Cortex-M fix: clear `ctx_saved` in the FP context save. |

**TF-M support in `wip_ra8m2`:**

 TF-M v2.3.0 runs on the Cortex-M85 (CPU0) and serves the Zephyr non-secure image through TrustZone. Supported targets are ek_ra8m2/r7ka8m2jflcac/cm85/ns` and `ek_ra8p1/r7ka8p1kflcac/cm85/ns`.

| Area | Status |
| --- | --- |
| Secure boot (BL2) | MCUboot-based BL2 in MRAM verifies two images, the TF-M secure image and the Zephyr non-secure image, with ML-DSA 87 signatures (`MCUBOOT_HW_KEY`: full public key in the image, hash checked against OTP). Upgrade strategy: `OVERWRITE_ONLY` with primary and secondary slots per image. Rollback protection through NV counters. |
| Image signing | The Zephyr build signs both images with ML-DSA 87 (`CONFIG_TFM_KEY_FILE_S`, `CONFIG_TFM_KEY_FILE_NS`, default: TF-M development keys) and produces `tfm_merged.hex` (BL2 + TF-M + NS). |
| Provisioning | Dummy provisioning only (`TFM_DUMMY_PROVISIONING`): HUK, IAK and BL2 key hashes are fixed values written to OTP on first boot. Using custom BL2 keys requires updating the key hashes in `bl2/src/provisioning.c`. The provisioning bundle flow is not supported. |
| OTP / NV counters | Emulated in a dedicated secure MRAM partition (`tfm-otp`), with backup copy. Erased by a chip erase, which triggers provisioning again. |
| SPM | IPC backend, isolation level 1, FPU enabled for secure and non-secure. |
| Crypto partition | PSA Crypto API through TF-PSA-Crypto 1.1.0, including ML-DSA 87 verification (mldsa-native driver, reduced-RAM mode). Non-secure Zephyr code uses it with `CONFIG_PSA_CRYPTO_PROVIDER_TFM`. |
| Internal Trusted Storage | Enabled, stored in secure MRAM (`tfm-its`, 16 KB). |
| Protected Storage | Enabled with encryption, stored in secure MRAM (`tfm-ps`, 32 KB). |
| Platform partition | Enabled: system reset and the Renesas ioctl service (interrupt CPU selection). |
| TrustZone setup | MRAM and SRAM secure/non-secure boundaries come from the partition data file (`bl2.rpd`), which `west flash -r rfp` programs before the images. |
| Clocks | Clock registers are secure. OCTACLK can be assigned to the non-secure side so that the NS OSPI_B driver can reprogram it. |
| Dual core | TF-M serves the CM85 only. The CM33 (CPU1) runs a separate non-secure Zephyr image that is not a TF-M client. It is started by the CM85 NS image, or after verification in the `tfm_dual_core_ospi` sample. |
| Tests | TF-M regression suites (`tests/modules/tf-m/regression`), including `tfm.regression.mldsa87` for EK-RA8M2 and EK-RA8P1. |

**Not supported / not enabled:**

| Feature | Note |
| --- | --- |
| Initial Attestation, Firmware Update partitions | Not enabled in the Zephyr integration. |
| Isolation levels 2 and 3 | Not validated on RA. |
| Image encryption, image binding, fault injection hardening (FIH) | Not enabled. |
| CM33 as TF-M mailbox client | The TF-M platform contains mailbox code, but Zephyr builds with `RA_CM33_NS_PRESENT=OFF`. |
| Non-secure image in external (OSPI) flash | Needs a TF-M flash driver for the external flash, not yet available. Code can still be executed from OSPI by the NS image, as in `mram_ospi_dispatch`. |
| Production provisioning | Only dummy provisioning is available. |

For on going PR on Zephyr upstream activity regarding Renesas RA MCU series on Zephyr, please visit: https://github.com/zephyrproject-rtos/zephyr/labels/platform%3A%20Renesas%20RA


## Special sample application

* [AWS MQTT demo application](https://github.com/renesas/zephyr/wiki/Run-AWS-IOT-core-MQTT-sample-on-EK%E2%80%90RA8M1)
* [MCUboot ML‐DSA‐87 post‐quantum secure boot on EK‐RA8P1](https://github.com/renesas/zephyr/wiki/MCUboot-ML%E2%80%90DSA%E2%80%9087-post%E2%80%90quantum-secure-boot-on-EK%E2%80%90RA8P1)
