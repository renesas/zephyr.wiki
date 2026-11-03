Followings are hardware connection and test samples for Y-RH850-U2C-292PIN-PB-T1-V1, for more detail on how to setup hardware connection, please visit [RH850/U2C 292pin User's Manual: Piggyback Board ](https://www.renesas.com/en/document/mat/rh850u2c-292pin-users-manual-piggyback-board-y-rh850-u2c-292pin-pb-t1-v1-rev401).

# Table of contents

- [Table of contents](#table-of-contents)
- [Option Byte Configuration](#option-byte-configuration)
- [Default UART Connection](#default-uart-connection)
- [Flash Command](#flash-command)
- [UART Sample](#uart-sample)
- [GPIO Sample](#gpio-sample)
- [Ethernet Sample](#ethernet-sample)
  - [1. Hardware Configuration](#1-hardware-configuration)
    - [Board](#board)
    - [Required Connections — ETNF0 Pin Mapping](#required-connections--etnf0-pin-mapping)
    - [Pin Control DTS](#pin-control-dts)
    - [PHY Configuration](#phy-configuration)
    - [Driver Kconfig Parameters](#driver-kconfig-parameters)
    - [DTS Node Reference](#dts-node-reference)
  - [2. IAR Toolchain — Known Limitation](#2-iar-toolchain--known-limitation)
  - [3. Sample Application — `samples/net/zperf`](#3-sample-application--samplesnetzperf)
    - [Expected Output](#expected-output)
  - [4. Sample Application — `samples/net/dhcpv4_client`](#4-sample-application--samplesnetdhcpv4_client)
    - [Expected Output](#expected-output-1)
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

# Default UART Connection

| HW               | Configurations    | Remark                             |
| ---------------- | ----------------- | ---------------------------------- |
| UART0_TX (P04_1) | CN14_5            | connect to USB-TTL module RX pin   |
| UART0_RX (P04_2) | CN14_7            | connect to USB-TTL module TX pin   |

The UART port can be accessed by connecting a USB-to-TTL converter to the UART0 TX and RX pins.

---------------------------------------------------------------------------------

# Flash Command
- Before using the flash command, follow this guide to install the [Renesas Flash Programmer (RFP) Host Tools](https://docs.zephyrproject.org/latest/develop/flash_debug/host-tools.html#renesas-flash-programmer-rfp-host-tools).

- Then, use the following command to flash the code to the board:
  - `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"`

---------------------------------------------------------------------------------

# UART Sample

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/uart/uart_basic_api`

---------------------------------------------------------------------------------

# GPIO Sample

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
   * Hardware configuration:
	 | LED Signal  | Jumper  | Configuration      |
	 | ----------- | ------- | ------------------ |
	 | LED10       | CN11    | Jumper on pins 1-2 |

    * Build command: `$ west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/basic/blinky`

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration:
	 | HW        | Board Pin       | Configurations                                 |
	 | --------- | --------------- | ---------------------------------------------- |
 	 | P02_4     | CN14_36         | Connect to P02_5 (CN14_37)                     |

   * Build command: `west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/gpio/gpio_basic_api`

---------------------------------------------------------------------------------

# Ethernet Sample

## 1. Hardware Configuration

### Board

- [RH850 Common Main board](https://www.renesas.com/en/design-resources/boards-kits/y-common-mb-t1-v1)
- [Ethernet Extension Board for 10BASE-T1S](https://www.renesas.com/en/design-resources/boards-kits/y-common-10base-t1s-nn)
- Renesas **Y-RH850-U2C-292PIN-PB-T1-V1** (r7f702600afabb)
- Ethernet T1S interface connected to **ETNF0** peripheral

### Required Connections — ETNF0 Pin Mapping

| Signal | Port Pin | Alternate Function | Description |
|--------|----------|--------------------|-------------|
| ETNF0 pin | PORT_20 pin 4 | ALT_OUT3 | Ethernet T1S signal |
| ETNF0 pin | PORT_20 pin 11 | ALT_OUT3 | Ethernet T1S signal |
| ETNF0 pin | PORT_22 pin 2 | ALT_OUT2 | Ethernet T1S signal |
| ETNF0 pin (direct) | PORT_20 pin 3 | ALT_OUT3 | Ethernet T1S signal |
| ETNF0 pin (direct) | PORT_20 pin 13 | ALT_OUT4 | Ethernet T1S signal |
| ETNF0 pin (direct) | PORT_21 pin 0 | ALT_OUT2 | Ethernet T1S signall |


### Pin Control DTS

Defined in `pb_rh850u2c_292pin_r7f702600afabb-pinctrl.dtsi`:

```dts
etnf0_default: etnf0_default {
    group1 {
        psels = <RH850_PSEL(PORT_20, 4, ALT_OUT3)>,
                <RH850_PSEL(PORT_20, 11, ALT_OUT3)>,
                <RH850_PSEL(PORT_22, 2, ALT_OUT2)>;
        drive-strength = "high";
    };
    group2 {
        psels = <RH850_PSEL(PORT_20, 3, ALT_OUT3)>,
                <RH850_PSEL(PORT_20, 13, ALT_OUT4)>,
                <RH850_PSEL(PORT_21, 0, ALT_OUT2)>;
        drive-strength = "high";
        renesas,direct-control;
    };
};
```

### PHY Configuration

| Parameter | Value |
|-----------|-------|
| PHY Type | CT25205 (T1S PHY) |
| PHY Address | 31 |
| Flow Control | Disabled |
| Network Speed | 10 Mbps |

### Driver Kconfig Parameters

| Config Symbol | Default | Range | Description |
|---------------|---------|-------|-------------|
| `CONFIG_ETH_RENESAS_RH850_ETNF` | y (auto) | — | Enable Renesas RH850 Ethernet T1S (10BASE-T1S) MAC driver |
| `CONFIG_ETH_RENESAS_RH850_ETNF_RX_THREAD_STACK_SIZE` | 1500 | — | RX processing thread stack size (bytes) |
| `CONFIG_ETH_RENESAS_RH850_ETNF_RX_THREAD_PRIORITY` | 2 | — | RX thread cooperative priority |
| `CONFIG_ETH_RENESAS_RH850_ETNF_MAX_BROADCAST_PKTS` | 0 | 0–65535 | Maximum continuous broadcast frames before filtering |

### DTS Node Reference

The ETNF0 peripheral node in `r7f7026xx.dtsi`:

```dts
/* ETNF0 MAC node */
etnf0: ethernet@ff1d0000 {
    compatible = "renesas,rh850-ethernet-etnf";
    reg = <0xff1d0000 0x77c>;
    interrupts = <536 0>;
    interrupt-parent = <&intc2>;
    phy-connection-type = "internal";
    mdio-interface = "shared";
    pma-filtered;
    status = "disabled";

    ct25205: phy {
        compatible = "renesas,ct25205-phy";
        phy-lsi-addr = <31>;
        plca-enable;
        plca-node-id = <0>;
        plca-node-count = <8>;
        plca-burst-count = <0>;
        plca-burst-timer = <128>;
        plca-to-timer = <32>;
        status = "okay";
    };
};
```

Enabled in `pb_rh850u2c_292pin_r7f702600afabb.dts`:

```dts
&etnf0 {
    pinctrl-0 = <&etnf0_default>;
    pinctrl-names = "default";
    status = "okay";
};
```

---------------------------------------------------------------------------------

## 2. IAR Toolchain — Known Limitation

Zephyr's POSIX socket layer (`CONFIG_POSIX_API`) is **not supported** with the IAR toolchain on RH850/U2C. The following components are therefore **skipped** on this platform:

| Category | Affected Component | Status |
|----------|--------------------|--------|
| **Zephyr net/sockets samples** | All of `samples/net/sockets/*` (including `http_get`, `http_client`, `echo_server`, etc.) |  Skipped — cannot build with IAR |
| **Third-party POSIX libraries** | Paho MQTT C client (`samples/net/mqtt_sn_publisher`) and any library depending on POSIX socket headers |  Skipped — cannot build with IAR |
| **SNTP** | `samples/net/sntp` (Zephyr version dependent) |  Skipped — may not build with IAR |
| **Socket API** | Customer code using `socket()`, `recv()`, `send()`, `close()`, `poll()`, `select()`, `fcntl()` | Not portable — requires Zephyr native BSD socket API |
| **Linux/POSIX code ports** | Customer code ported from Linux or other POSIX environments | Requires porting effort to Zephyr native socket API |

**Samples validated with IAR on RH850/U2C:**

- `samples/net/zperf`
- `samples/net/dhcpv4_client`

---------------------------------------------------------------------------------

## 3. Sample Application — `samples/net/zperf`

The [zperf](https://docs.zephyrproject.org/latest/samples/net/zperf/README.html) sample is an Ethernet network benchmark tool that measures upload and download throughput using TCP or UDP. It relies on DHCPv4 to obtain an IP address automatically.

**Board-specific files added:**

- `samples/net/zperf/boards/pb_rh850u2c_292pin_r7f702600afabb.conf`

**Build command:**

```bash
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb samples/net/zperf
```

**Board config (`pb_rh850u2c_292pin_r7f702600afabb.conf`):**

```kconfig
CONFIG_NET_DHCPV4=y
CONFIG_NET_IPV6=n
CONFIG_NET_CONFIG_MY_IPV4_ADDR=""
CONFIG_NET_CONFIG_PEER_IPV4_ADDR=""
CONFIG_NET_PKT_RX_COUNT=10
CONFIG_NET_PKT_TX_COUNT=10
CONFIG_NET_BUF_RX_COUNT=30
CONFIG_NET_BUF_TX_COUNT=30
CONFIG_NET_BUF_DATA_SIZE=512
CONFIG_POSIX_API=n
```


### Expected Output

After boot, the board acquires an IP via DHCPv4 and the Zephyr shell becomes available. The boot sequence observed:

```
[00:00:00.000,000] <inf> eth_renesas_etnf: ETNF0 10BASE-T1S driver initialized
[00:00:00.026,000] <inf> phy_renesas_ct25205: PHY CT25205 Initialized
*** Booting Zephyr OS build v4.3.0-2T58-gdb608d403e81 ***
[00:00:00.026,000] <inf> net_config: Initializing network
[00:00:00.026,000] <inf> net_config: Waiting interface 1 (0xfe003d70) to be up...
[00:00:00.527,000] <inf> eth_renesas_etnf: Link UP — 10BASE-T1S half-duplex 10 Mbps
[00:00:00.527,000] <inf> net_config: Interface 1 (0xfe003d70) coming up
[00:00:00.528,000] <inf> net_config: Running dhcpv4 client...
[00:00:06.540,000] <inf> net_dhcpv4: Received: 192.168.10.11
[00:00:06.540,000] <inf> net_config: IPv4 address: 192.168.10.11
[00:00:06.540,000] <inf> net_config: Lease time: 43200 seconds
[00:00:06.540,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:06.540,000] <inf> net_config: Router: 192.168.10.1
```

Run zperf commands from the shell:

**TCP Upload — `zperf tcp upload <server_ip> <port> <duration_s> <packet_size>`:**

```
uart:~$ zperf tcp upload 192.168.10.1 5001 10 1K
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1000 bytes
Rate:         10 Kbps
Starting...
-
Upload completed!
Duration:      10.00 s
Num packets:   11071
Num errors:    0 (retry or fail)
Rate:          8.85 Mbps
```

![TCP Upload evidence](images/tcp_upload.png)

**TCP Download — `zperf tcp download <port> <server_ip>`:**

```
# Zephyr
uart:~$ zperf tcp download 5001 192.168.10.11
New TCP session started.
TCP session ended
  Duration:   10.32 s
  rate:       9.24 Mbps
New TCP session started.
TCP session ended
  Duration:   10.33 s
  rate:       9.23 Mbps
New TCP session started.
TCP session ended
  Duration:   10.32 s
  rate:       9.24 Mbps
New TCP session started.
TCP session ended
  Duration:   10.33 s
  rate:       9.23 Mbps
```

![TCP Download evidence](images/tcp_download.png)

**UDP Download — `zperf udp download <port> <server_ip>`:**

```
uart:~$ zperf udp download 5001 192.168.10.11
UDP server started on port 5001
[00:00:51.025,000] <inf> net_zperf: Binding to 192.168.10.11
[00:00:51.025,000] <inf> net_zperf: Listening on port 5001
New session started.
End of session!
 duration:            10.07 s
 received packets:    11486
 nb packets lost:     7
 nb packets outorder: 0
 jitter:              2.78 ms
 rate:                9.34 Mbps
New session started.
End of session!
 duration:            10.06 s
 received packets:    11482
 nb packets lost:     6
 nb packets outorder: 0
 jitter:              2.80 ms
 rate:                9.34 Mbps
```

![UDP Download evidence](images/udp_download.png)

**UDP Upload — `zperf udp upload <server_ip> <port> <duration_s> <packet_size> <rate>`:**

```
uart:~$ zperf udp upload 192.168.10.1 5001 10 1K 10M
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1000 bytes
Rate:         10.00 Mbps
Starting...
Rate:         10.00 Mbps
Packet duration 781 us
-
Upload completed!
Statistics:            server    (client)
Duration:              9.99 s    (10.00 s)
Num packets:           11485     (11485)
Num packets out order: 0
Num packets lost:      0
Jitter:                855 us
Rate:                  9.18 Mbps    (9.18 Mbps)
uart:~$ zperf udp upload 192.168.10.1 5001 10 1K 10M
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1000 bytes
Rate:         10.00 Mbps
Starting...
Rate:         10.00 Mbps
Packet duration 781 us
-
Upload completed!
Statistics:            server    (client)
Duration:              10.00 s    (10.00 s)
Num packets:           11493     (11493)
Num packets out order: 0
Num packets lost:      0
Jitter:                855 us
Rate:                  9.18 Mbps    (9.18 Mbps)
```

![UDP Upload evidence](images/udp_upload.png)

---

## 4. Sample Application — `samples/net/dhcpv4_client`

The [dhcpv4_client](https://docs.zephyrproject.org/latest/samples/net/dhcpv4_client/README.html) sample demonstrates automatic IPv4 address acquisition via DHCPv4 on the Ethernet T1S interface. No overlay is required — the existing board support for `pb_rh850u2c_292pin_r7f702600afabb` is sufficient.

**Build command:**

```bash
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb samples/net/dhcpv4_client
```

### Expected Output


![dhcpv4_client evidence](images/dhcpv4_client.png)

> **Note:** The warning `DHCP server provided more DNS servers than can be saved` is non-critical and does not affect DHCPv4 functionality.

---------------------------------------------------------------------------------

---------------------------------------------------------------------------------

# ADC Samples

The ADC module supports ADC conversion validation for this board.

## ADC Hardware Connection

| Board | ADC input | I/O Pin |Board pin | Configuration |
| ----- | --------- | ------- |--------- | ------------- |
| Y-RH850-U2C-292PIN-PB-T1-V1 | ANA10 | AP0_4 | CN15_7 | Connect to CN12-1 (5.0 V pull-up) |
| | ANA11 | AP0_5 | CN15_8 | Connect to CN12-3 (5.0 V pull-up) |
| | ANA01 | AP0_1 | CN13_5 | Connect to CN12-5 (5.0 V pull-up) |
| | AAVREFH | | JP1 [2-3] | AAVREFH 5.0V |
| | Pull-up | | JP14 [1-2] | Pull-up 5.0V |

## ADC Samples

* [adc_dt](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_dt/README.html)(`samples/drivers/adc/adc_dt`)

  * Hardware configuration: 
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/adc/adc_dt
    ```
  * Expected Output:
    ```
    - adc@ff9a2000, channel 0: 4093 = 4996 mV
    ...
    ```

* [adc_sequence](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_sequence/README.html)(`samples/drivers/adc/adc_sequence`)

  * Hardware configuration: 
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/adc/adc_sequence
    ```
  * Expected Output:
    ```
    - adc@ff9a2000, channel 0, 5 sequence samples:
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
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/adc/adc_stream -T sample.drivers.adc.adc_stream.rh850-adck-stream
    ```

  * Expected Output:
    ```
    ADC data for adc@ff9a2000 channel 0 (5.000000) 1783500000ns
    ADC data for adc@ff9a2000 channel 1 (5.000000) 1783500000ns
    ADC data for adc@ff9a2000 channel 2 (5.000000) 1783500000ns
    ...
    ```

## ADC zTests

* **zTest adc_api** (`tests/drivers/adc/adc_api`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/adc/adc_api
    ```

* **zTest adc_accuracy_test** (`tests/drivers/adc/adc_accuracy_test`)

  * Hardware configuration:
      - ADC: refer to [ADC Hardware Connection](#adc-sample).
      - UART: refer to [Default UART Connection](#default-uart-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/adc/adc_accuracy_test
    ```


---------------------------------------------------------------------------------

# PWM3P Sample

The PWM3P module drives a 3-phase PWM: three complementary high-side/low-side output pairs (U/V/W) sharing one period (default 4000 counts) and one deadtime (default 240 counts). The pwm3p, pic0 nodes are disabled by default and are enabled by the board overlay of the sample/tests.

## PWM3P Hardware Connection

No external connection is required. Observe the outputs (pins selected in `pwm3p0_default` of the sample overlay `samples/drivers/pwm3p/boards/pb_rh850u2c_292pin_r7f702600afabb-c.overlay`):

| PWM3P Output | MCU Pin         | Configuration                            |
| ------------ | --------------- | ---------------------------------------- |
| U high       | P10_2 (CN13_54) | Probe with logic analyzer / oscilloscope |
| U low        | P10_3 (CN13_51) | Probe with logic analyzer / oscilloscope |
| V high       | P10_4 (CN13_52) | Probe with logic analyzer / oscilloscope |
| V low        | P10_5 (CN13_48) | Probe with logic analyzer / oscilloscope |
| W high       | P10_6 (CN13_49) | Probe with logic analyzer / oscilloscope |
| W low        | P10_7 (CN13_44) | Probe with logic analyzer / oscilloscope |

## PWM3P Samples

* **pwm3p** (`samples/drivers/pwm3p`): sweeps the shared duty cycle of the three phases between 25% and 75% once per second.

  * Hardware configuration: Refer to [PWM3P Hardware Connection](#pwm3p-hardware-connection).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/pwm3p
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
  west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/pwm3p/<test>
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
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/soc/renesas/rh850/pic/pic_config_equivalence
    ```


---------------------------------------------------------------------------------

## PWM Sample

### 1. Hardware Configuration

#### Required Connections
Only the pins wired on the board are configured:
| Signal | Port Pin | Alternate Function | Board Pin | Description |
|--------|----------|--------------------|-----------|-------------|
| TAUD0O1 | P17_1 | ALT_OUT11 | CN13_41 | PWM Output Function |
| TAUD0O2 | P17_2 | ALT_OUT11 | CN13_42 | PWM Output Function |
| TAUD0I6 | P06_6 | ALT_IN7 | CN15_32 | PWM Capture Function, connect to P17_1 (CN13_41)|

**Note:** Pins with `renesas,direct-control` property set require direct control register configuration.

### 2. DTS Node Reference

The SoC devicetree only contains the SoC settings; the board devicetree adds pins.

**PWM (`dts/rh850/renesas/rh850u2c/r7f7026.dtsi`):**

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
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c ./samples/basic/blinky_pwm
```


# RTC Sample

The RH850 MCU U2x RTC driver (`drivers/rtc/rtc_renesas_rh850.c`) provides calendar, alarm and update-callback functions through the Zephyr RTC API. The instructions below cover the regular PB targets in the [Support Board List](#support-board-list).

## RTC Hardware Connection

RTC0 uses the internal low-speed oscillator, configured for 240 kHz in the current integration. No additional RTC signal wiring is required.

Connect the board power supply and J-Link debug probe. Connect the board console UART to the host using the [Default UART Connection](#default-uart-connection), and open the serial terminal at **115200 baud, 8 data bits, no parity and 1 stop bit**.

The examples use `pb_rh850u2c_292pin/r7f702600afabb-c`. Replace this target with the required PB board/SoC from the supported-device and board lists.

## RTC Samples

(`samples/drivers/rtc`): Set a fixed initial date/time, then read and print the RTC calendar approximately once per second.

Build and flash from the Zephyr directory:

```bash
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/rtc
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
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/rtc/rtc_api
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
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/rtc/shell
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
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/rtc/rtc_api_helpers
west flash
```

```bash
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/rtc/rtc_utils
west flash
```
---------------------------------------------------------------------------------

# CANFD Sample

The RH850 U2C CANFD driver supports Classical CAN and CAN FD frames through the Zephyr CAN API. This board selects CANFD0 through `zephyr,canbus`; the channel is enabled in its board DTS.

Normal and internal-loopback modes are supported. CAN FD and manual bus-off recovery are enabled through their corresponding Kconfig options.

The current integration supports multiple channels, per-channel receive FIFOs and acceptance filters, and hardware priority TX Queues with TX History for transmit completion tracking. The TX queue depth defaults to 8 pending frames per channel and can be configured from 3 to 16 with `CONFIG_CAN_RENESAS_RH850_TX_QUEUE_DEPTH`.

## CANFD Hardware Connection

The table lists the MCU pins selected by this board's default CAN channel pinctrl configuration.

| Board | Default Channel | MCU TX I/O Pin | MCU RX I/O Pin |
| ----- | --------------- | ------------- | ------------- |
| Y-RH850-U2C-292PIN-PB-T1-V1 | CANFD0 | P02_2 | P02_0 |

The U2C piggy board is already connected directly to the transceiver; no additional TX/RX jumper wires are required. For external communication, use the main-board CAN bus connector routed to CAN0. CANH, CANL and reference ground must still be connected to the external CAN node or PCAN adapter.

**Connection to another CANFD node or a PCAN adapter**

Connect CANH to CANH, CANL to CANL and the reference ground, with 120-ohm termination at both bus ends. Use the CANH/CANL signals on the transceiver side of the board.

Connect the PCAN adapter to the host PC by USB. Use [PCAN-View for the babbling sample](#babbling-sample), or run the [host test with Twister](#host-test) and its python-can configuration.

Use CANFD-capable transceivers and a matching bitrate on both ends. The nominal bitrate defaults to 125 kbit/s; the FD data-phase bitrate defaults to 1 Mbit/s when FD support is enabled.

## CANFD Samples

The following examples use `pb_rh850u2c_292pin/r7f702600afabb-c`.

For other supported SoC variants, replace the SoC part of the `-b` or `-p` target using the [supported device list](https://github.com/renesas/zephyr/wiki/Renesas-RH850-Zephyr-Support#supported-device-list).

### Counter Sample

(`samples/drivers/can/counter`): Send standard-ID LED messages and extended-ID counter messages.

  * Hardware configuration: internal loopback is enabled by default (`CONFIG_LOOPBACK_MODE=y`); no external peer is required. This sample uses Classical CAN frames on the CANFD controller. For external communication, add `-- -DCONFIG_LOOPBACK_MODE=n` to the build command and use the connection above.
  * Build and flash:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/can/counter
    west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"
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
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/can/babbling -- -DCONFIG_SAMPLE_CAN_BABBLING_FD_MODE=y
    west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"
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
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/can/api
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
    west twister -v --short-build-path -p pb_rh850u2c_292pin/r7f702600afabb-c --device-testing --device-serial COM9 -X can:pcan -T tests/drivers/can/host/ --west-flash="--tool-opt=-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"
    ```

    Replace `COM9` with the board's actual serial port if needed. Confirm that `drivers.can.host` passes in the final Twister/pytest results. A successful build alone is not an executed host-test result.

### Shell Test

(`tests/drivers/can/shell`): Verify CAN shell command behavior using `zephyr,fake-can`.

  * Hardware configuration: no external connection; this test does not validate physical CANFD communication.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/can/shell
    ```

### Timing Test

(`tests/drivers/can/timing`): Verify nominal and FD data-phase bit-timing calculations.

  * Hardware configuration: no external peer is required.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/can/timing
    ```

For the standalone API, shell and timing tests, flash the required image with `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"` after its build. Use the Twister command above to build, flash and execute the host test.
