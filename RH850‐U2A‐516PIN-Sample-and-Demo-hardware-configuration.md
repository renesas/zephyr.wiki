Followings are hardware connection and test samples for Y-RH850-U2A-516PIN-PB-T1-V1, for more detail on how to setup hardware connection, please visit [RH850/U2A 516pin User's Manual: Piggyback Board](https://www.renesas.com/en/document/mat/rh850u2a-516pin-users-manual-piggyback-board-y-rh850-u2a-516pin-pb-t1-v1?r=25430711).

# Table of contents

- [Table of contents](#table-of-contents)
- [Option Byte Configuration](#option-byte-configuration)
- [Power Supply Requirement](#power-supply-requirement)
- [**Default UART Connection**](#default-uart-connection)
- [Flash command](#flash-command)
- [UART Sample](#uart-sample)
- [GPIO Sample](#gpio-sample)
- [ADC Sample](#adc-sample)
  - [ADC Hardware Connection](#adc-hardware-connection)
  - [ADC Samples](#adc-samples)
  - [ADC zTests](#adc-ztests)
- [PWM3P Sample](#pwm3p-sample)
  - [PWM3P Hardware Connection](#pwm3p-hardware-connection)
  - [PWM3P Samples](#pwm3p-samples)
  - [PWM3P zTests](#pwm3p-ztests)
- [PIC Sample](#pic-sample)
  - [PIC Hardware Connection](#pic-hardware-connection)
  - [PIC zTests](#pic-ztests)
- [PWM Sample](#pwm-sample)
- [RTC Sample](#rtc-sample)
  - [RTC Hardware Connection](#rtc-hardware-connection)
  - [RTC Samples](#rtc-samples)
  - [RTC zTests](#rtc-ztests)
- [PSI5 Sample](#psi5-sample)
  - [PSI5 Hardware Connection](#psi5-hardware-connection)
  - [PSI5 Samples](#psi5-samples)
  - [PSI5 zTests](#psi5-ztests)
- [SENT Sample](#sent-sample)
  - [SENT Hardware Connection](#sent-hardware-connection)
  - [SENT Samples](#sent-samples)
  - [SENT zTests](#sent-ztests)
- [CANFD Sample](#canfd-sample)
  - [CANFD Hardware Connection](#canfd-hardware-connection)
  - [CANFD Samples](#canfd-samples)
    - [Counter Sample](#counter-sample)
    - [Babbling Sample](#babbling-sample)
  - [CANFD Tests](#canfd-tests)
    - [API Test](#api-test)
    - [Host Test](#host-test)
    - [Shell Test](#shell-test)
    - [Timing Test](#timing-test)
---------------------------------------------------------------------------------
# Option Byte Configuration
Before flashing the RH850/X2x devices, verify that the OPBT3[0:1] settings are configured as follows:
- STMSEL0 = 0
- STMSEL1 = 0

This configuration enables Normal Operating Mode and allows flash programming via the Nexus/LPD debug interface.

# Power Supply Requirement
The piggyback board requires a 3.3V power supply via CN10 and CN8. Alternative, the piggyback board may be connected to
the [Y-RH850-X2x-MB-T1-V1][Y-RH850-X2x-MB-T1-V1]

# Default UART Connection

| HW               | Board Pin | Configuration                    |
| ---------------- | --------- | -------------------------------- |
| UART0_TX (P10_0) | CN16_C23  | connect to USB-TTL module RX pin |
| UART0_RX (P10_5) | CN16_B27  | connect to USB-TTL module TX pin |

The UART port can be accessed by connecting a USB-to-TTL converter to the UART0 TX and RX pins.

# Flash command
- Before using the flash command, follow this guide to install the [Renesas Flash Programmer (RFP) Host Tools](https://docs.zephyrproject.org/latest/develop/flash_debug/host-tools.html#renesas-flash-programmer-rfp-host-tools).

- Then, use the following command to flash the code to the board:
  - `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 40"`

---------------------------------------------------------------------------------

# UART Sample

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/uart/uart_basic_api`

---------------------------------------------------------------------------------

# GPIO Sample

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
   * Hardware configuration:
	 | LED Signal | Jumper | Configuration      |
	 | ---------- | ------ | ------------------ |
	 | LED2       | P11    | Jumper on pins 1-2 |

    * Build command: `$ west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/basic/blinky`

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration:
	 | HW   | Board Pin | Configurations             |
	 | ---- | --------- | -------------------------- |
	 | P3_3 | CN13_A9   | Connect to CN3_2 (CN13_B7) |

   * Build command: `west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/gpio/gpio_basic_api`

---------------------------------------------------------------------------------

# ADC Sample

The ADC module supports ADC conversion validation for this board.

## ADC Hardware Connection

| Board | ADC input | I/O Pin |Board pin | Configuration |
| ----- | --------- | ------- |--------- | ------------- |
| Y-RH850-U2A-516PIN-PB-T1-V1 | AN010 | AP0_4 | CN14_A28 | Connect to CN12-1 (5.0 V pull-up) |
| | AN011 | AP0_5 | CN14_A29 | Connect to CN12-3 (5.0 V pull-up) |
| | Pull-up | | JP25[2-1] | 5.0V pull-up |
| | A0VREFH | | JP33 [1-2] | A0VREFH 5.0V |
| | A0VCC | | JP32 [1-2] | A0VCC 5.0V |

## ADC Samples

* [adc_dt](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_dt/README.html) (`samples/drivers/adc/adc_dt`)

  * Hardware configuration: 
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/adc/adc_dt
    ```
  * Expected Output:
    ```
    - adc@ffca0000, channel 0: 4093 = 4996 mV
    ...
    ```

* [adc_sequence](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_sequence/README.html) (`samples/drivers/adc/adc_sequence`)

  * Hardware configuration: 
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/adc/adc_sequence
    ```
  * Expected Output:
    ```
    - adc@ffca0000, channel 0, 5 sequence samples:
    - 4094 = 4997mV
    - 4094 = 4997mV
    - 4094 = 4997mV
    - 4092 = 4995mV
    - 4093 = 4996mV
    ...
    ```

* [adc_stream](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_stream/README.html) (`samples/drivers/adc/adc_stream`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/adc/adc_stream -T sample.drivers.adc.adc_stream.rh850-adcj-stream
    ```
  * Expected Output:
    ```
    ADC data for adc@ffca0000 channel 0 (5.000000) 1783500000ns
    ADC data for adc@ffca0000 channel 1 (5.000000) 1783500000ns
    ...
    ```

## ADC zTests

* **zTest adc_api** (`tests/drivers/adc/adc_api`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/adc/adc_api
    ```

* **zTest adc_accuracy_test** (`tests/drivers/adc/adc_accuracy_test`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/adc/adc_accuracy_test
    ```
[Y-RH850-X2x-MB-T1-V1]: <https://www.renesas.com/en/design-resources/boards-kits/y-rh850-x2x-mb-t1-v1>


---------------------------------------------------------------------------------

# PWM3P Sample

The PWM3P module drives a 3-phase PWM: three complementary high-side/low-side output pairs (U/V/W) sharing one period (default 4000 counts) and one deadtime (default 240 counts). The pwm3p, pic0 nodes are disabled by default and are enabled by the board overlay of the sample/tests.

## PWM3P Hardware Connection

No external connection is required. Observe the outputs (pins selected in `pwm3p0_default` of the sample overlay `samples/drivers/pwm3p/boards/pb_rh850u2a_516pin_r7f702300bebbc-c.overlay`):

| PWM3P Output | MCU Pin          | Configuration                            |
| ------------ | ---------------- | ---------------------------------------- |
| U high       | P02_2 (CN15_A28) | Probe with logic analyzer / oscilloscope |
| U low        | P02_3 (CN15_A29) | Probe with logic analyzer / oscilloscope |
| V high       | P02_4 (CN15_C27) | Probe with logic analyzer / oscilloscope |
| V low        | P02_5 (CN15_A30) | Probe with logic analyzer / oscilloscope |
| W high       | P02_6 (CN15_C28) | Probe with logic analyzer / oscilloscope |
| W low        | P02_7 (CN16_A1)  | Probe with logic analyzer / oscilloscope |

## PWM3P Samples

* **pwm3p** (`samples/drivers/pwm3p`): sweeps the shared duty cycle of the three phases between 25% and 75% once per second.

  * Hardware configuration: Refer to [PWM3P Hardware Connection](#pwm3p-hardware-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/pwm3p
    ```

  * Expected output:

    ```
    PWM3P ready: period=4000 counts, counter clock=80000000 Hz (PWM freq=20000 Hz)
    Cycle-end callback registered
    PWM3P output enabled, sweeping duty 25%..75%
    ```

  * Expected waveform: the six outputs (UP/UN, VP/VN, WP/WN) are complementary with deadtime. The debugger is halted at the same line in each capture, so the `duty_percent` / `duty_cycles` values shown correspond to the waveform below them.

    **Duty 25%** (`duty_cycles` = 1000 / `period_cycles` = 4000)

    ![PWM3P duty 25%](images/pwm3p_sample_duty_25.png)

    **Duty 50%** (`duty_cycles` = 2000 / `period_cycles` = 4000)

    ![PWM3P duty 50%](images/pwm3p_sample_duty_50.png)

    **Duty 75%** (`duty_cycles` = 3000 / `period_cycles` = 4000)

    ![PWM3P duty 75%](images/pwm3p_sample_duty_75.png)

**Notes:**

* The per-period (cycle-end) callback is only available when the `pwm3p` node has an `interrupts` property.
* The period must be an even number of counts and >= 2, and the deadtime must not exceed half of the period.
* PWM3P generates triangle-wave PWM with deadtime through PIC; other TAUD functions (e.g. input capture) are not part of this driver.

## PWM3P zTests

* **zTest pwm3p_api** (`tests/drivers/pwm3p/pwm3p_api`)
  * Hardware configuration: No additional connection.

* **zTest pwm3p_taud3p_sync** (`tests/drivers/pwm3p/pwm3p_taud3p_sync`)
  * Hardware configuration: No additional connection.

* **zTest pwm3p_duty_cycles** (`tests/drivers/pwm3p/pwm3p_duty_cycles`)
  * Hardware configuration: Refer to [PWM3P Hardware Connection](#pwm3p-hardware-connection).

* **zTest pwm3p_deadtime_safety** (`tests/drivers/pwm3p/pwm3p_deadtime_safety`)
  * Hardware configuration: Refer to [PWM3P Hardware Connection](#pwm3p-hardware-connection).

* Build command (replace `<test>` with the test name):

  ```bash
  west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/pwm3p/<test>
  ```


---------------------------------------------------------------------------------

# PIC Sample

The PIC (Peripheral Interconnect Controller) routes signals between on-chip peripherals. It has no standalone sample: it is configured from devicetree and used by other modules (e.g. PWM3P module). The PIC node `pic0` is disabled by default and is enabled by the overlay of the sample/test.

## PIC Hardware Connection

No external connection is required.

## PIC zTests

* **zTest pic_config_equivalence** (`tests/soc/renesas/rh850/pic/pic_config_equivalence`):

  * Register-level test: after boot, reads the PIC ADC trigger registers (PIC20/PIC21) and compares every one of them with the values the board overlay must produce.
  * Hardware configuration: No additional connection.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/soc/renesas/rh850/pic/pic_config_equivalence
    ```


---------------------------------------------------------------------------------

# PWM Sample

## 1. Hardware Configuration

### Required Connections
Only the pins wired on the board are configured:
| Signal | Port Pin | Alternate Function | Board Pin | Description |
|--------|----------|--------------------|-----------|-------------|
| TAUD0O1 | P02_1 | ALT_OUT6 | CN15_A23 | PWM Output Function |
| TAUD0O1 | P02_2 | ALT_OUT6 | CN15_A28 | PWM Output Function |
| TAUD0I6 | P11_6 | ALT_IN6 | CN16_A26 | PWM Capture Function, connect to P02_1 (CN15_A23)|

**Note:** Pins with `renesas,direct-control` property set require direct control register configuration.

## 2. DTS Node Reference

The SoC devicetree only contains the SoC settings; the board devicetree adds pins.

**PWM (`dts/rh850/renesas/rh850u2a/r7f70230.dtsi`):**

```dts
pwm0_ch0: pwm@ffbf4000 {
	compatible = "renesas,rh850-taud-pwm";
	/* RH850/U2A User's Manual, TAUD chapter: DNFACTL0 and DNFAEN0. */
	reg = <0xffbf4000 0x100>, <0xffed0a00 0x08>;
	reg-names = "taud", "dnfa";
	unit = <0>;
	channel = <0>;
	interrupt-parent = <&intc1_pe0>;
	clocks = <&cgc RH850_PCLK(TAUD, 0, PCLK)>;
	clock-source = <0>;
	clock-divider = <5>;
	interrupts = <10 1>;
	#pwm-cells = <3>;
	#address-cells = <1>;
	#size-cells = <0>;
	status = "disabled";

	pwm0_ch1: channel@1 {
		reg = <1>;
		channel-mode = "synchronized";
		status = "disabled";
	};

	pwm0_ch2: channel@2 {
		reg = <2>;
		channel-mode = "synchronized";
		status = "disabled";
	};

	pwm0_ch6: channel@6 {
		reg = <6>;
		interrupts = <13 1>;
		channel-mode = "independent";
		status = "disabled";
	};
};
```

## 3. Sample Application — `samples/basic/blinky_pwm`

The [PWM Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky_pwm/README.html) sample is an LED using the PWM API. It generates a PWM signal with a 50% duty cycle and periodically changes the PWM frequency. The board devicetree provides both normal (PWM_POLARITY_NORMAL) and inverted (PWM_POLARITY_INVERTED) polarity configurations. Since the standard Zephyr blinky_pwm sample uses only one PWM LED configuration during execution, normal polarity is used by default, while inverted polarity can be selected separately for validation.

**Build commands:**
```bash
west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c ./samples/basic/blinky_pwm
```


# RTC Sample

The RH850 MCU U2x RTC driver (`drivers/rtc/rtc_renesas_rh850.c`) provides calendar, alarm and update-callback functions through the Zephyr RTC API. The instructions below cover the regular PB targets in the [Support Board List](https://github.com/renesas/zephyr/wiki/Renesas-RH850-Zephyr-Support#supported-board-list).

## RTC Hardware Connection

RTC0 uses the internal low-speed oscillator, configured for 240 kHz in the current integration. No additional RTC signal wiring is required.

Connect the board power supply and J-Link debug probe. Connect the board console UART to the host using the [Default UART Connection](#default-uart-connection), and open the serial terminal at **115200 baud, 8 data bits, no parity and 1 stop bit**.

The examples use `pb_rh850u2a_516pin/r7f702300bebbc-c`. Replace this target with the required PB board/SoC from the supported-device and board lists.

## RTC Samples

(`samples/drivers/rtc`): Set a fixed initial date/time, then read and print the RTC calendar approximately once per second.

Build and flash from the Zephyr directory:

```bash
west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/rtc
west flash
```

Each application start sets the RTC to `2024-11-17 04:19:00`. Confirm that the printed time keeps increasing:

```text
RTC date and time: 2024-11-17 04:19:00
RTC date and time: 2024-11-17 04:19:01
RTC date and time: 2024-11-17 04:19:02
```

## RTC zTests

### RTC API Test

(`tests/drivers/rtc/rtc_api`): Verify calendar set/get, time progression, alarm configuration/readback, alarm notification and periodic update callbacks. This suite exercises the physical RTCA driver.

```bash
west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/rtc/rtc_api
west flash
```

Check the final result for:

```text
TESTSUITE rtc_api succeeded
PROJECT EXECUTION SUCCESSFUL
```

`test_y2k` is expected to be skipped because it starts in 1999, outside the driver's supported year range. Invalid-input checks can produce error messages; assess the final test summary when determining the result.

### RTC Shell Test

(`tests/drivers/rtc/shell`): Verify RTC shell command parsing, date/time formatting and error handling with a fake RTC and the dummy shell backend.

```bash
west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/rtc/shell
west flash
```

This is a software command test. Physical RTC behavior is covered by the API test above.

### RTC Helper and Utility Tests

These suites verify software conversion and validation helpers. They do not measure physical RTC accuracy or validate hardware calibration.

| Test Location | Purpose |
| ------------- | ------- |
| `tests/drivers/rtc/rtc_api_helpers` | Verify RTC structure conversion and frequency-to-calibration calculations. |
| `tests/drivers/rtc/rtc_utils` | Verify calendar/alarm field validation and range checks. |

Build and flash the required suite:

```bash
west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/rtc/rtc_api_helpers
west flash
```

```bash
west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/rtc/rtc_utils
west flash
```
---------------------------------------------------------------------------------

# PSI5 Sample

The PSI5 (Peripheral Sensor Interface 5) driver (`drivers/psi5/psi5_renesas_rh850.c`) receives sensor data frames and serial messages and transmits sync/data frames through the PSI5 API (`include/zephyr/drivers/psi5/psi5.h`). The sample and test overlays enable channel 0 of PSI50 (sync pulse period 500 us, 125 kbit/s receive rate, receive slot 0 with 10 data bits and parity).

## PSI5 Hardware Connection

| Signal | I/O Pin | Alternate Function |
| ------ | ------- | ------------------ |
| PSI50TX | P04_15 | ALT_OUT6 |
| PSI50RX | P04_14 | ALT_IN7 |

The pins are selected by `psi50_default` in the overlays of `samples/drivers/psi5` and `tests/drivers/psi5`. The board connector pins are not described in the source; refer to the board manual.

## PSI5 Samples

* **psi5** (`samples/drivers/psi5`): Register the receive callbacks, start the sync pulses and transmit a long frame (data `0x1234`) on channel 0.

  * Hardware configuration: a PSI5 sensor must be connected to the PSI50 pins above (the sample uses the `psi5-0` alias).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/psi5
    ```

  * Output format: `Transmitted data on channel 0` after each transmission, and `Received a frame on channel 0, ...` for each received frame.

## PSI5 zTests

* **zTest psi5_api** (`tests/drivers/psi5/psi5_api`): Verify sync start/stop, receive callback registration and transmit with and without callback.

  * Hardware configuration: no sensor is required by the test source.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/psi5/psi5_api
    ```

* **zTest psi5_rx** (`tests/drivers/psi5/psi5_rx`): Receive Manchester-coded PSI5 frames generated by a test-only sensor emulator.

  * Hardware configuration: wire **P22_0** (emulator output) to **P04_14** (PSI50RX).
  * Build commands (synchronous data frame, asynchronous serial message, asynchronous data frame):

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/psi5/psi5_rx
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/psi5/psi5_rx -- -DEXTRA_DTC_OVERLAY_FILE="async.overlay;smc.overlay"
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/psi5/psi5_rx -- -DEXTRA_DTC_OVERLAY_FILE="async.overlay"
    ```

---------------------------------------------------------------------------------

# SENT Sample

The SENT (Single Edge Nibble Transmission) driver (`drivers/sent/sent_renesas_rh850.c`) receives SENT frames through the SENT API (`include/zephyr/drivers/sent/sent.h`). The sample overlay enables channel 0 of SENT1 (6 data nibbles, 3 us clock tick, enhanced serial slow-message format, successive calibration pulse method 2).

## SENT Hardware Connection

| Signal | I/O Pin | Alternate Function |
| ------ | ------- | ------------------ |
| SENT1 RX | P03_5 | ALT_IN3 |

The pin is selected by `sent1_default` in the board pinctrl. The board connector pin is not described in the source; refer to the board manual.

## SENT Samples

* **sent** (`samples/drivers/sent`): Receive SENT frames on SENT1.

  * Hardware configuration: a SENT sensor must be connected to the SENT1 RX pin above (the sample uses the `sent0` alias).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/sent
    ```

## SENT zTests

The emulator tests generate SENT waveforms with TAUD0 (channel 1 output, **P02_1**), so no sensor is needed. Wire **P02_1** (TAUD0O1) to the **P03_5** (SENT1 RX) pin and connect the board GND to the emulator GND.

* **zTest sent_emu** (`tests/drivers/sent/sent_emu`): Receive enhanced-serial SENT frames with CPU data transfer.
* **zTest sent_emu_dma** (`tests/drivers/sent/sent_emu_dma`): The same test with DMA data transfer.
* **zTest sent_emu_feature_test** (`tests/drivers/sent/sent_emu_feature_test`): Pause pulse (variable and fixed length), Fast Channel CRC (recommended and legacy), calibration pulse error recovery and multi-channel variants; the variants are listed in `tests.yaml`.

  * Build commands:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/sent/sent_emu
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/sent/sent_emu_dma
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/sent/sent_emu_feature_test
    ```

---------------------------------------------------------------------------------

# CANFD Sample

The RH850 U2A CANFD driver supports Classical CAN and CAN FD frames through the Zephyr CAN API. This board selects CANFD0 through `zephyr,canbus`; the channel is enabled in its board DTS.

Normal and internal-loopback modes are supported. CAN FD and manual bus-off recovery are enabled through their corresponding Kconfig options.

The current integration supports multiple channels, per-channel receive FIFOs and acceptance filters, and hardware priority TX Queues with TX History for transmit completion tracking. The TX queue depth defaults to 8 pending frames per channel and can be configured from 3 to 16 with `CONFIG_CAN_RENESAS_RH850_TX_QUEUE_DEPTH`.

## CANFD Hardware Connection

The table lists the MCU pins selected by this board's default CAN channel pinctrl configuration.

| Board | Default Channel | MCU TX I/O Pin | MCU RX I/O Pin |
| ----- | --------------- | ------------- | ------------- |
| Y-RH850-U2A-516PIN-PB-T1-V1 | CANFD0 | P02_7 | P02_6 |

**Piggy-board connection to the main-board transceiver (CAN0)**

**TX** and **RX** below are the signal labels on the **transceiver on the main board**. The **CNxx pin numbers are on the piggy board**. Connect both jumper wires as follows:

| Main-board transceiver signal | Piggy-board connector pin |
| ----------------------------- | ------------------------- |
| TX | CN16 Pin A1 |
| RX | CN15 Pin C28 |

For external communication, use the main-board CAN bus connector routed to CAN0.

**Connection to another CANFD node or a PCAN adapter**

Connect CANH to CANH, CANL to CANL and the reference ground, with 120-ohm termination at both bus ends. Use the CANH/CANL signals on the transceiver side of the board.

Connect the PCAN adapter to the host PC by USB. Use [PCAN-View for the babbling sample](#babbling-sample), or run the [host test with Twister](#host-test) and its python-can configuration.

Use CANFD-capable transceivers and a matching bitrate on both ends. The nominal bitrate defaults to 125 kbit/s; the FD data-phase bitrate defaults to 1 Mbit/s when FD support is enabled.

## CANFD Samples

The following examples use `pb_rh850u2a_516pin/r7f702300bebbc-c`.

For other supported SoC variants, replace the SoC part of the `-b` or `-p` target using the [supported device list](https://github.com/renesas/zephyr/wiki/Renesas-RH850-Zephyr-Support#supported-device-list).

### Counter Sample

(`samples/drivers/can/counter`): Send standard-ID LED messages and extended-ID counter messages.

  * Hardware configuration: internal loopback is enabled by default (`CONFIG_LOOPBACK_MODE=y`); no external peer is required. This sample uses Classical CAN frames on the CANFD controller. For external communication, add `-- -DCONFIG_LOOPBACK_MODE=n` to the build command and use the connection above.
  * Build and flash:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/can/counter
    west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 40"
    ```

  * Expected output (filter IDs and message ordering can vary):

    ```text
    Finished init.
    Counter received: 0
    Counter received: 1
    Counter received: 2
    ```

### Babbling Sample

(`samples/drivers/can/babbling`): Continuously transmit frames with the configured identifier.

  * Hardware configuration: refer to CANFD Hardware Connection above. Connect the board CANH, CANL and reference ground to a CANFD-capable PCAN adapter, with the bus terminated at both ends. PCAN-View is used to receive and acknowledge the frames.
  * Build and flash: the command below enables FD frames and keeps the default standard 11-bit identifier `0x010`.

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c samples/drivers/can/babbling -- -DCONFIG_SAMPLE_CAN_BABBLING_FD_MODE=y
    west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 40"
    ```

  * PCAN-View setup and verification:

    1. Install the PCAN adapter driver and open PCAN-View. Select the adapter channel connected to the board, for example the channel corresponding to `PCAN_USBBUS1`.
    2. Enable CAN FD and set the nominal bitrate to **125 kbit/s** and the data-phase bitrate to **1 Mbit/s**. For custom timing, use an 80 MHz clock; nominal BRP/TSEG1/TSEG2/SJW = `40/13/2/1`, data BRP/TSEG1/TSEG2/SJW = `4/14/5/1`.
    3. Leave **Listen-Only** disabled so the adapter can acknowledge the board's frames. Allow standard 11-bit ID `0x010` through the receive filter and connect to the channel.
    4. Start or reset the board with the babbling image. In PCAN-View, open **Receive / Transmit** and check the **Receive** list. The **CAN-ID** should show **`010` in hexadecimal (`0x010`)**, and its **Count** should keep increasing as frames arrive continuously. The frame type should indicate CAN FD for the build command above.
    5. If the board defines `sw0`, pressing that button stops transmission and the received-frame count stops increasing.

    PCAN-View normally groups repeated frames in one receive row; an increasing Count is the confirmation of continuous transmission. See the [PCAN-USB FD manual, PCAN-View section](https://www.peak-system.com/produktcd/Pdf/English/PCAN-USB-FD_UserMan_eng.pdf) for the connection dialog and receive-table fields.

  * Expected startup output for CANFD0:

    ```text
    babbling on canfd0 with standard (11-bit) CAN ID 0x010, RTR 0, CAN FD 1
    ```

## CANFD Tests

### API Test

(`tests/drivers/can/api`): Verify controller APIs, filters, Classical CAN and FD frame exchange, and mode changes.

  * Hardware configuration: frame exchange uses internal loopback; no external peer is required.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/can/api
    ```

### Host Test

(`tests/drivers/can/host`): Verify bidirectional frame exchange between the board and a host adapter, including CAN FD and BRS frames. Use Twister to build, flash and execute the pytest host checks; a standalone build/flash does not confirm this test.

  * Hardware and software configuration: refer to CANFD Hardware Connection above. Connect a CANFD-capable PCAN adapter to the board, install its driver and make python-can available in the Python environment used by Twister. Use a nominal bitrate of **125 kbit/s** and a data-phase bitrate of **1 Mbit/s**.
  * Windows python-can configuration:

    Create or edit **`%APPDATA%\can.ini`**, normally `C:\Users\<username>\AppData\Roaming\can.ini`. Python-can searches this location automatically; see its [configuration-file rules](https://github.com/hardbyte/python-can/blob/main/doc/configuration.rst#configuration-file).

    From PowerShell:

    ```powershell
    notepad "$env:APPDATA\can.ini"
    ```

    File contents:

    ```ini
    [pcan]
    interface = pcan
    channel = PCAN_USBBUS1
    fd = True

    f_clock = 80000000

    nom_brp = 40
    nom_tseg1 = 13
    nom_tseg2 = 2
    nom_sjw = 1

    data_brp = 4
    data_tseg1 = 14
    data_tseg2 = 5
    data_sjw = 1
    ```

    `PCAN_USBBUS1` must identify the adapter channel connected to the board. The `-X can:pcan` argument below selects the `[pcan]` context. Python-can environment settings such as `CAN_CHANNEL` or `CAN_CONFIG` can override file settings; check these if a different channel is selected.

  * Build, flash and run the host test from the Zephyr directory, in the activated Python environment:

    ```powershell
    west twister -v --short-build-path -p pb_rh850u2a_516pin/r7f702300bebbc-c --device-testing --device-serial COM9 -X can:pcan -T tests/drivers/can/host --west-flash="--tool-opt=-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 40"
    ```

    Replace `COM9` with the board's actual serial port if needed. Confirm that `drivers.can.host` passes in the final Twister/pytest results. A successful build alone is not an executed host-test result.

### Shell Test

(`tests/drivers/can/shell`): Verify CAN shell command behavior using `zephyr,fake-can`.

  * Hardware configuration: no external connection; this test does not validate physical CANFD communication.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/can/shell
    ```

### Timing Test

(`tests/drivers/can/timing`): Verify nominal and FD data-phase bit-timing calculations.

  * Hardware configuration: no external peer is required.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2a_516pin/r7f702300bebbc-c tests/drivers/can/timing
    ```

For the standalone API, shell and timing tests, flash the required image with `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 40"` after its build. Use the Twister command above to build, flash and execute the host test.
