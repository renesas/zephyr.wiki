Followings are hardware connection and test samples for Y-RH850-U2B-292PIN-PB-T1-V1, for more detail on how to setup hardware connection, please visit [RH850/U2B 292pin User's Manual: Piggyback Board ](https://www.renesas.com/en/document/mat/y-rh850-u2b-292pin-pb-t1-v1-users-manual).

# Table of contents

- [Table of contents](#table-of-contents)
- [Option Byte Configuration](#option-byte-configuration)
- [Default UART Connection](#default-uart-connection)
- [Flash command](#flash-command)
- [UART Sample](#uart-sample)
- [GPIO Sample](#gpio-sample)
- [PWM3P Sample](#pwm3p-sample)
  - [PWM3P Hardware Connection](#pwm3p-hardware-connection)
  - [PWM3P Samples](#pwm3p-samples)
  - [PWM3P zTests](#pwm3p-ztests)
- [PIC Sample](#pic-sample)
  - [PIC Hardware Connection](#pic-hardware-connection)
  - [PIC zTests](#pic-ztests)
- [PWM Sample](#pwm-sample)
- [ADC Sample](#adc-sample)
  - [ADC Hardware Connection](#adc-hardware-connection)
  - [ADC Samples](#adc-samples)
  - [ADC zTests](#adc-ztests)

---------------------------------------------------------------------------------
# Option Byte Configuration
Before flashing the RH850/X2x devices, verify that the OPBT3[0:1] settings are configured as follows:
- STMSEL0 = 0
- STMSEL1 = 0

# Default UART Connection

| HW               | Board Pin        | Configuration                      |
| ---------------- | ---------------- | ---------------------------------- |
| UART0_TX (P02_6) | CN15_44          | connect to USB-TTL module RX pin   |
| UART0_RX (P02_5) | CN15_43          | connect to USB-TTL module TX pin   |

The UART port can be accessed by connecting a USB-to-TTL converter to the UART0 TX and RX pins.

# Flash command
- Before using the flash command, follow this guide to install the [Renesas Flash Programmer (RFP) Host Tools](https://docs.zephyrproject.org/latest/develop/flash_debug/host-tools.html#renesas-flash-programmer-rfp-host-tools).

- Then, use the following command to flash the code to the board:
  - `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"`

---------------------------------------------------------------------------------

# UART Sample

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/drivers/uart/uart_basic_api`

---------------------------------------------------------------------------------

# GPIO Sample

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
   * Hardware configuration:
	 | LED Signal  | Jumper  | Configuration        |
	 | ----------- | ------- | -------------------- |
	 | LED2        | CN7     | Jumper on pins 15-16 |

    * Build command: `$ west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c samples/basic/blinky`

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration:
	 | HW        | Board Pin       | Configurations                                 |
	 | --------- | --------------- | ---------------------------------------------- |
 	 | P34_0     | CN5_12          | Connect to P34_1 (CN5_11)                      |

   * Build command: `west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/drivers/gpio/gpio_basic_api`


---------------------------------------------------------------------------------

# PWM3P Sample

The PWM3P module drives a 3-phase PWM: three complementary high-side/low-side output pairs (U/V/W) sharing one period (default 4000 counts) and one deadtime (default 240 counts). The pwm3p, pic0 nodes are disabled by default and are enabled by the board overlay of the sample/tests.

## PWM3P Hardware Connection

No external connection is required. Observe the outputs (pins selected in `pwm3p0_default` of the sample overlay `samples/drivers/pwm3p/boards/pb_rh850u2b_292pin_r7f70254xafabb-c.overlay`):

| PWM3P Output | MCU Pin          | Configuration                            |
| ------------ | ---------------- | ---------------------------------------- |
| U high       | P12_5 (CN14_C37) | Probe with logic analyzer / oscilloscope |
| U low        | P12_3 (CN14_D38) | Probe with logic analyzer / oscilloscope |
| V high       | P12_0 (CN14_C33) | Probe with logic analyzer / oscilloscope |
| V low        | P12_1 (CN14_D34) | Probe with logic analyzer / oscilloscope |
| W high       | P12_2 (CN14_C35) | Probe with logic analyzer / oscilloscope |
| W low        | P12_6 (CN14_D36) | Probe with logic analyzer / oscilloscope |

## PWM3P Samples

* **pwm3p** (`samples/drivers/pwm3p`): sweeps the shared duty cycle of the three phases between 25% and 75% once per second.

  * Hardware configuration: Refer to [PWM3P Hardware Connection](#pwm3p-hardware-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c samples/drivers/pwm3p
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
  west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/drivers/pwm3p/<test>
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
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/soc/renesas/rh850/pic/pic_config_equivalence
    ```


---------------------------------------------------------------------------------

## PWM Sample

### 1. Hardware Configuration

#### Required Connections
Only the pins wired on the board are configured:
| Signal | Port Pin | Alternate Function | Board Pin | Description |
|--------|----------|--------------------|-----------|-------------|
| TAUD0O1 | P00_1 | ALT_OUT6 | CN15_64 (A32) | PWM Output Function |
| TAUD0O2 | P00_2 | ALT_OUT6 | CN15_65 (B33) | PWM Output Function |
| TAUD0I6 | P10_6 | ALT_IN11 | CN15_56 (A28) | PWM Capture Function, connect to P00_1 (CN15_64 (A32))|

**Note:** Pins with `renesas,direct-control` property set require direct control register configuration.

### 2. DTS Node Reference

The SoC devicetree only contains the SoC settings; the board devicetree adds pins.

**PWM (`dts/rh850/renesas/rh850u2b/r7f7025xx.dtsi`):**

```dts
pwm0_ch0: pwm@ffbf4000 {
	compatible = "renesas,rh850-taud-pwm";
	reg = <0xffbf4000 0x100>;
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

### 3. Sample Application — `samples/basic/blinky_pwm`

The [PWM Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky_pwm/README.html) sample is an LED using the PWM API. It generates a PWM signal with a 50% duty cycle and periodically changes the PWM frequency. The board devicetree provides both normal (PWM_POLARITY_NORMAL) and inverted (PWM_POLARITY_INVERTED) polarity configurations. Since the standard Zephyr blinky_pwm sample uses only one PWM LED configuration during execution, normal polarity is used by default, while inverted polarity can be selected separately for validation.

**Build commands:**
```bash
west build -p always -b pb_rh850u2b_468pin/r7f70254xafabg-c ./samples/basic/blinky_pwm
```

---------------------------------------------------------------------------------

# ADC Sample

The ADC module supports ADC conversion validation for this board.

## ADC Hardware Connection

| Board | ADC input | I/O Pin |Board pin | Configuration |
| ----- | --------- | ------- |--------- | ------------- |
| Y-RH850-U2B-292PIN-PB-T1-V1 | AN010 | AN01_0 | CN5_38 | Connect to CN29-10 (5.0 V pull-up) |
| | AN011 | AN01_1 | CN15_2 | Connect to CN29-12 (5.0 V pull-up) |
| | A0VREFH | | CN10 [8-9] | A0VREFH 5.0V |
| | A0VCC | | CN10 [11-12] | A0VCC 5.0V |

## ADC Samples

* [adc_dt](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_dt/README.html)(`samples/drivers/adc/adc_dt`)

  * Hardware configuration: 
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c samples/drivers/adc/adc_dt
    ```
  * Expected Output:
    ```
    - adc@ffca0000, channel 0: 4093 = 4996 mV
    ...
    ```

* [adc_sequence](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_sequence/README.html)(`samples/drivers/adc/adc_sequence`)

  * Hardware configuration: 
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c samples/drivers/adc/adc_sequence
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

* [adc_stream](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_stream/README.html)(`samples/drivers/adc/adc_stream`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).

  * Build command:

    ```bash
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c samples/drivers/adc/adc_stream -T sample.drivers.adc.adc_stream.rh850-adck-stream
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
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/drivers/adc/adc_api
    ```

* **zTest adc_accuracy_test** (`tests/drivers/adc/adc_accuracy_test`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2b_292pin/r7f70254xafabb-c tests/drivers/adc/adc_accuracy_test
    ```
