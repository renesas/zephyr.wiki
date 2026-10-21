The following content in this page describe current Zephyr support status for Renesas RX MCU family, for detail about RX MCU, please visit [RX 32-Bit Performance / Efficiency MCUs](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus)

## Table of contents

* [List of supported RX devices on Zephyr](#List-of-supported-RX-devices-on-Zephyr)
* [HWIP support status](#HWIP-support-status)
* [Build and Flash guideline](#Build-and-Flash-guideline)
* [WIP integration branch information](#WIP-integration-branch-information)

## List of supported RX devices on Zephyr

| MCU line | Device name | Status | Samples and demo Hardware connection|
| -------- | ----------- | ------ | ---------------- |
| - | QEMU RX     | Available on Zephyr main repository <br> [QEMU Zephyr documentation](https://docs.zephyrproject.org/latest/boards/qemu/rx/doc/index.html) | |
| RXv1 | [RSK-RX130](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx130-512kb-starter-kit-renesas-starter-kit-rx130-512kb)   | Available on Zephyr main repository <br> [RSK-RX130 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/rsk_rx130/doc/index.html) | [RSK-RX130-512KB Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/RSKRX130-Sample-configuration) |
| RXv2 | [FPB-RX140](https://www.renesas.com/en/design-resources/boards-kits/fpb-rx140) | Available on Zephyr main repository <br> [FPB-RX140 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_rx140/doc/index.html) | |
| RXv2 | [RSK-RX140](https://www.renesas.com/en/design-resources/boards-kits/rsk-rx140) | Available on Zephyr main repository <br> [RSK-RX140 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/rsk_rx140/doc/index.html) | |
| RXv2 | [FPB-RX14T](https://www.renesas.com/en/design-resources/boards-kits/fpb-rx14t#documents) | Available on Zephyr main repository <br> [FPB-RX14T Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_rx14t/doc/index.html) | |
| RXv2| [MCB-RX14T](https://www.renesas.com/en/design-resources/boards-kits/mcb-rx14t) | Available on Zephyr main repository <br> [MCB-RX14T Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/mcb_rx14t/doc/index.html) | |
| RXv3 | [EK-RX261](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ek-rx261-evaluation-kit-rx261-mcu-group) | Available on Zephyr main repository <br> [EK-RX261 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_rx261/doc/index.html) | [EK-RX261 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RX261-Sample-Configuration) |
| RXv3 | [FPB-RX261](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/fpb-rx261-fast-prototyping-board-rx261-mcu-group) | Available on Zephyr main repository <br> [FPB-RX261 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_rx261/doc/index.html) | [FPB-RX261 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/FPB%E2%80%90RX261-Sample-Configuration) |
| RXv3 | [MCB-RX26T](https://www.renesas.com/en/design-resources/boards-kits/mcb-rx26t-type-b) | Available on Zephyr main repository <br> [MCB-RX26T Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/mcb_rx26t/doc/index.html) | [MCB-RX26T Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/MCB%E2%80%90RX26T-Sample-Configuration) |
| RXv3e | [EK-RX74M](https://www.renesas.com/en/design-resources/boards-kits/ek-rx74m) | Available on Zephyr main repository <br> [EK-RX74M Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_rx74m/doc/index.html) | |
| RXv3e | [EK-RX74N](https://www.renesas.com/en/design-resources/boards-kits/ek-rx74n) | Available on Zephyr main repository <br> [EK-RX74N Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_rx74n/doc/index.html) | |

## HWIP support status

| Zephyr driver | Status | Board | Renesas HW IP |
| ------------- | ------ | ----- | ------------- |
| [Clock control](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html) | *Available* | All available devices | CGC |
| [System Timer](https://docs.zephyrproject.org/latest/doxygen/html/group__timer__apis.html) | *Available* | All available devices | CMT |
| Interrupt controller | *Available* | All available devices | ICU *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, MCB-RX26T)* <br> ICUm *(EK-RX74M, EK-RX74N)* <br> ICU group interrupt *(MCB-RX26T, EK-RX74M, EK-RX74N)* |
| External interrupt | *Available* | RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, EK-RX261, FPB-RX261, EK-RX74M, EK-RX74N | IRQ *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, EK-RX261, FPB-RX261)* <br> IRQ (ICUm) *(EK-RX74M, EK-RX74N)* |
| [Pin control](https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html) | *Available* | All available devices | MPC *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, MCB-RX26T)* <br> PFS *(EK-RX74M, EK-RX74N)* |
| [GPIO](https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html) | *Available* | All available devices | I/O Ports *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, MCB-RX26T)* <br> I/O Ports (IOPORT) *(EK-RX74M, EK-RX74N)* |
| [UART](https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html) | *Available* | All available devices | SCI *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, MCB-RX26T)* <br> SCI-B *(EK-RX74M, EK-RX74N)* |
| [I2C](https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html) | *Available* | All available devices | RIIC *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, MCB-RX26T)* <br> SCI-B (I2C mode) *(EK-RX74M, EK-RX74N)* |
| [SPI](https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html) | *Available* | RSK-RX130, RSK-RX140, EK-RX261, FPB-RX261, EK-RX74M, EK-RX74N | RSPI *(RSK-RX130, RSK-RX140, EK-RX261, FPB-RX261)* <br> SPI-B *(EK-RX74M, EK-RX74N)* <br> SCI-B (SPI mode) *(EK-RX74M, EK-RX74N)* |
| [ADC](https://docs.zephyrproject.org/latest/hardware/peripherals/adc.html) | *Available* | RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, EK-RX74M, EK-RX74N | ADC *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261)* <br> ADC-B *(EK-RX74M, EK-RX74N)* |
| [PWM](https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html) | *Available* | RSK-RX130, RSK-RX140, FPB-RX140, EK-RX74M | MTU *(RSK-RX130, RSK-RX140, FPB-RX140)* <br> GPT *(EK-RX74M)* |
| [Flash](https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html) | *Available* | All available devices | Flash controller *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX261, FPB-RX261, MCB-RX26T)* <br> MRAM controller *(EK-RX74M, EK-RX74N)* <br> XSPI *(EK-RX74M, EK-RX74N)* |
| [Watchdog](https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html) | *Available* | RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T, EK-RX74M, EK-RX74N | IWDT *(RSK-RX130, RSK-RX140, FPB-RX140, FPB-RX14T, MCB-RX14T)* <br> IWDT (FSP-based) *(EK-RX74M, EK-RX74N)* |
| [Comparator](https://docs.zephyrproject.org/latest/hardware/peripherals/comparator.html) | *Available* | RSK-RX130, FPB-RX14T, MCB-RX14T | LVD |
| [Input](https://docs.zephyrproject.org/latest/services/input/index.html) | *Available* | RSK-RX130 | CTSU |
| [PM](https://docs.zephyrproject.org/latest/services/pm/index.html) | *Available* | RSK-RX130 | LPC |
| DTC | *Available* | All available devices | DTC |
| [CAN](https://docs.zephyrproject.org/latest/hardware/peripherals/can/index.html) | *Available* | EK-RX74M, EK-RX74N | CAN FD |
| [Counter](https://docs.zephyrproject.org/latest/hardware/peripherals/counter.html) | *Available* | EK-RX74M, EK-RX74N | TMR |
| [RTC](https://docs.zephyrproject.org/latest/hardware/peripherals/rtc.html) | *Available* | EK-RX74M, EK-RX74N | RTC |
| [Entropy](https://docs.zephyrproject.org/latest/hardware/peripherals/entropy.html) | *Available* | EK-RX74M, EK-RX74N | RSIP-E50D TRNG |
| [Ethernet](https://docs.zephyrproject.org/latest/connectivity/networking/api/ethernet.html) | *Available* | EK-RX74M, EK-RX74N | RMAC <br> MDIO <br> ESWM |
| [SDHC](https://docs.zephyrproject.org/latest/hardware/peripherals/sdhc.html) | *Available* | EK-RX74M, EK-RX74N | SDHC |
| [USB device](https://docs.zephyrproject.org/latest/connectivity/usb/device_next/usb_device.html) | *Available* | EK-RX74M, EK-RX74N | USBHS (UDC) |
| Memory controller | *Available* | EK-RX74M, EK-RX74N | XSPI PSRAM |

## Build and Flash guideline

For required tool and environment setup to develop Zephyr, please check: [Getting started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

**Build command:**
  `$ west build -b rsk_rx130@512kb -p always samples/basic/blinky`

**Flash command:**
  `$ west flash`

## WIP integration branch information

| Branch name | Information |
| ------ | ------ |
| [wip_rx](https://github.com/renesas/zephyr/tree/wip_rx) | Summarize of feature added in this milestone for RX Zephyr: <br> + Update base to Zephyr v4.2.0-rc1 <br> + EK-RX261, FPB-RX261 and MCB-RX26T boards support (included SCI, Pinctrl, GPIO, CGC) <br> Added the below drivers support (for EK-RX261, FPB-RX261 only) <br> + I2C <br> + SPI <br> + Flash <br> + ADC <br> + LVD <br> + WDT |