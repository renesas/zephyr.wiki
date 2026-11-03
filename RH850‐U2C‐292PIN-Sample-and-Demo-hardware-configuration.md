Followings are hardware connection and test samples for Y-RH850-U2C-292PIN-PB-T1-V1, for more detail on how to setup hardware connection, please visit [RH850/U2C 292pin User's Manual: Piggyback Board ](https://www.renesas.com/en/document/mat/rh850u2c-292pin-users-manual-piggyback-board-y-rh850-u2c-292pin-pb-t1-v1-rev401).

# Table of contents

- [Table of contents](#table-of-contents)
- [Option Byte Configuration](#option-byte-configuration)
- [Default UART Connection](#default-uart-connection)
- [Flash Command](#flash-command)
- [UART Sample](#uart-sample)
- [GPIO Sample](#gpio-sample)
- [Ethernet Sample](#ethernet-sample)
  - [1. Ethernet Interfaces and Selection](#1-ethernet-interfaces-and-selection)
  - [2. Hardware Configuration — Ethernet T1S (ETNF)](#2-hardware-configuration--ethernet-t1s-etnf)
  - [3. Hardware Configuration — Ethernet TSN (ETND)](#3-hardware-configuration--ethernet-tsn-etnd)
  - [4. Driver Kconfig Parameters](#4-driver-kconfig-parameters)
  - [5. DTS Node Reference](#5-dts-node-reference)
  - [6. IAR Toolchain — Known Limitation](#6-iar-toolchain--known-limitation)
  - [7. Sample Application — `samples/net/zperf`](#7-sample-application--samplesnetzperf)
  - [8. Sample Application — `samples/net/dhcpv4_client`](#8-sample-application--samplesnetdhcpv4_client)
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
- [I2S Sample](#i2s-sample)
  - [I2S Hardware Connection](#i2s-hardware-connection)
  - [I2S Samples](#i2s-samples)
  - [I2S zTests](#i2s-ztests)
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

## 1. Ethernet Interfaces and Selection

RH850/U2C provides two Ethernet MACs:

| MAC | Interface | PHY | SoC |
|-----|-----------|-----|-----|
| ETNF0 (Ethernet T1S) | 10BASE-T1S, half duplex, PLCA | CT25205, integrated (MDIO address 31) | r7f702600afabb-c, r7f702606afabb-c, r7f702613afabb-c, r7f702616afabb-c |
| ETND0 (Ethernet TSN) | 10/100 Mbps MII | External PHY module (LAN8700, MDIO address `0x1f`) | r7f702600afabb-c, r7f702606afabb-c, r7f702613afabb-c, r7f702616afabb-c |

Only one Ethernet interface is used at a time. ETNF0 is the default interface of the sample board files; ETND0 is selected with the board overlay `etnd.overlay`.

All Ethernet nodes are disabled in the board devicetree; the sample board overlays enable the interface.

**Selecting ETND0:**

The board provides `boards/renesas/pb_rh850u2c_292pin/dts/etnd.overlay`. It disables ETNF0 and enables ETND0, its MDIO controller and the PHY, so ETND0 becomes the only network interface:

```bash
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/net/zperf -- -DEXTRA_DTC_OVERLAY_FILE="etnd.overlay"
```

---------------------------------------------------------------------------------

## 2. Hardware Configuration — Ethernet T1S (ETNF)

### Board

- [RH850 Common Main board](https://www.renesas.com/en/design-resources/boards-kits/y-common-mb-t1-v1)
- [Ethernet Extension Board for 10BASE-T1S](https://www.renesas.com/en/design-resources/boards-kits/y-common-10base-t1s-nn)
- [Y-RH850-U2C-292PIN-PB-T1-V1](https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2c-292pin-pb-t1-v1)
- Ethernet T1S interface connected to **ETNF0** peripheral

### Required Connections — ETNF0 Pin Mapping

Only the pins wired on the board are configured:

| Signal | Port Pin | Alternate Function | Description |
|--------|----------|--------------------|-------------|
| ETS0_TX | PORT_20 pin 4 | ALT_OUT3 | Transmit data |
| ETS0_RX_MDC | PORT_20 pin 3 | ALT_OUT3 | Receive data / MDC (direct control) |
| ETS0_ED_MDIO | PORT_20 pin 13 | ALT_OUT4 | Energy detect / MDIO (direct control) |

**Note:** Pins with `renesas,direct-control` property set require direct control register configuration.

### Board Connection

1. Plug the piggyback board into the RH850 Common Main board.
2. Plug the [Ethernet Extension Board for 10BASE-T1S](https://www.renesas.com/en/design-resources/boards-kits/y-common-10base-t1s-nn) into the RH850 Common Main board.

### PHY Configuration

| Parameter | Value |
|-----------|-------|
| PHY Type | CT25205 (T1S PHY) |
| PHY Address | 31 |
| MDIO interface | `shared` (ETS0_RX_MDC + ETS0_ED_MDIO) |
| PMA mode | Filtered (`pma-filtered`) |
| PLCA | Enabled, node ID 0, node count 8, burst count 0, burst timer 128, TO timer 32 |
| Network Speed | 10 Mbps, half duplex |

PLCA parameters are set in the board devicetree (`&ct25205` node) and can be changed in an application overlay.

---------------------------------------------------------------------------------

## 3. Hardware Configuration — Ethernet TSN (ETND)

### Board

- [RH850 Common Main board](https://www.renesas.com/en/design-resources/boards-kits/y-common-mb-t1-v1)
- [Y-RH850-U2C-292PIN-PB-T1-V1](https://www.renesas.com/en/design-resources/boards-kits/y-rh850-u2c-292pin-pb-t1-v1)
- [Y-COMMON-100BASE-TX-LAN8700](https://www.renesas.com/en/design-resources/boards-kits/y-common-100base-tx-lan8700) PHY module (LAN8700, 10/100 Mbps), connected over MII to **ETND0**

### Required Connections — ETND0 Pin Mapping

| Signal | Port Pin | Alternate Function | Direction |
|--------|----------|--------------------|-----------|
| ETH0_MII_TXD0 | PORT_21 pin 2 | ALT_OUT6 | Output |
| ETH0_MII_TXD1 | PORT_21 pin 3 | ALT_OUT4 | Output |
| ETH0_MII_TXD2 | PORT_20 pin 9 | ALT_OUT7 | Output |
| ETH0_MII_TXD3 | PORT_20 pin 10 | ALT_OUT7 | Output |
| ETH0_MII_TX_EN | PORT_20 pin 5 | ALT_OUT4 | Output |
| ETH0_MII_TX_ER | PORT_20 pin 6 | ALT_OUT3 | Output |
| ETH0_MII_RXD0 | PORT_20 pin 0 | ALT_IN3 | Input |
| ETH0_MII_RXD1 | PORT_20 pin 1 | ALT_IN3 | Input |
| ETH0_MII_RXD2 | PORT_10 pin 1 | ALT_IN5 | Input |
| ETH0_MII_RXD3 | PORT_10 pin 2 | ALT_IN9 | Input |
| ETH0_MII_RX_CLK | PORT_10 pin 3 | ALT_IN4 | Input |
| ETH0_MII_TX_CLK | PORT_21 pin 1 | ALT_IN5 | Input |
| ETH0_MII_RX_ER | PORT_20 pin 12 | ALT_IN3 | Input |
| ETH0_MII_RX_DV | PORT_20 pin 2 | ALT_IN2 | Input |
| ETH0_MDC | PORT_22 pin 0 | ALT_OUT3 | Output |
| ETH0_MDIO | PORT_22 pin 1 | ALT_OUT3 | Bidirectional (direct control) |

### PHY Reset Pin

| Signal | Port Pin |
|--------|----------|
| PHY reset (active low) | P21_10 |

### Board Connection

1. Plug the piggyback board into the RH850 Common Main board.
2. Plug the [Y-COMMON-100BASE-TX-LAN8700](https://www.renesas.com/en/design-resources/boards-kits/y-common-100base-tx-lan8700) PHY module into the RH850 Common Main board.

### PHY Configuration

| Parameter | Value |
|-----------|-------|
| PHY Type | LAN8700 (generic `ethernet-phy` driver) |
| PHY Address | `0x1f` (31) |
| Connection | MII |
| Supported speeds | 10BASE / 100BASE, full duplex (auto-negotiation) |
| MAC address | `74:90:50:54:53:4e` (board default) |

---------------------------------------------------------------------------------

## 4. Driver Kconfig Parameters

**ETNF (`drivers/ethernet/Kconfig.renesas_rh850`):**

| Config Symbol | Default | Description |
|---------------|---------|-------------|
| `CONFIG_ETH_RENESAS_RH850_ETNF` | y (auto, when `etnf0` is enabled) | Renesas RH850 Ethernet T1S MAC driver |
| `CONFIG_ETH_RENESAS_RH850_ETNF_RX_THREAD_STACK_SIZE` | 1500 | RX thread stack size (bytes) |
| `CONFIG_ETH_RENESAS_RH850_ETNF_RX_THREAD_PRIORITY` | 2 | RX thread cooperative priority |
| `CONFIG_ETH_RENESAS_RH850_ETNF_USE_ZEROCOPY` | n | Zero-copy TX/RX mode |
| `CONFIG_ETH_RENESAS_RH850_ETNF_ADDR_FILTER` | n | Destination address filter table, from the `zephyr,mac-address-filter` devicetree property |

**ETND (`drivers/ethernet/Kconfig.renesas_rh850`):**

| Config Symbol | Default | Description |
|---------------|---------|-------------|
| `CONFIG_ETH_RENESAS_RH850_ETND` | y (auto, when `etnd0` is enabled) | Renesas RH850 Ethernet TSN MAC driver |
| `CONFIG_ETH_RENESAS_RH850_ETND_RX_THREAD_STACK_SIZE` | 1600 | RX thread stack size (bytes) |
| `CONFIG_ETH_RENESAS_RH850_ETND_RX_THREAD_PRIORITY` | 2 | RX thread cooperative priority |
| `CONFIG_ETH_RENESAS_RH850_ETND_USE_ZEROCOPY` | y | Zero-copy TX/RX mode |
| `CONFIG_ETH_RENESAS_RH850_ETND_ADDR_FILTER` | n | Destination address filter table, from the `zephyr,mac-address-filter` devicetree property |
| `CONFIG_MDIO_RENESAS_RH850_ETND` | y (auto, when `etnd0_mdio` is enabled) | ETND MDIO controller driver |

**Buffer counts** are devicetree properties of the MAC node:

| Property | Node | Default | Range | Description |
|----------|------|---------|-------|-------------|
| `txb0-num` | `etnf0`, `etnd0` | 8 | 1–64 | TX buffer count of queue 0 |
| `rxb0-num` | `etnf0`, `etnd0` | 8 | 1–64 | RX buffer count of queue 0 |
| `txq0-max-frame-size` | `etnd0` | 1518 | 64–4095 | Maximum TX frame size |
| `rxq0-max-frame-size` | `etnd0` | 1514 | 64–4095 | Maximum RX frame size, FCS excluded (set 1518 with `CONFIG_NET_VLAN`) |

---------------------------------------------------------------------------------

## 5. DTS Node Reference

The SoC devicetree only contains the SoC settings; the board devicetree adds pins, MAC address and PHY settings.

**SoC devicetree** (`dts/rh850/renesas/rh850u2c/r7f7026xx-u2c4.dtsi`):

```dts
etnf0: ethernet@ff1d0000 {
	compatible = "renesas,rh850-ethernet-etnf";
	reg = <0xff1d0000 0x77c>;
	interrupts = <536 0>;
	interrupt-parent = <&intc2>;
	clocks = <&cgc RH850_PCLK(ETNF, 0, CLKC_HBUS)>;
	phy-connection-type = "internal";
	status = "disabled";

	ct25205: phy {
		compatible = "renesas,ct25205-phy";
		phy-lsi-addr = <31>;
		status = "disabled";
	};
};

etnd0: ethernet@ff940000 {
	compatible = "renesas,rh850-ethernet-etnd";
	reg = <0xff940000 0xc1c>;
	interrupts = <520 0>;
	interrupt-parent = <&intc2>;
	interrupt-names = "data";
	clocks = <&cgc RH850_PCLK(ETND, 0, CLKC_HBUS)>;
	channel = <0>;
	status = "disabled";
};

etnd0_mdio: mdio@ff943810 {
	compatible = "renesas,rh850-etnd-mdio";
	reg = <0xff943810 0x8>;
	clocks = <&cgc RH850_PCLK(ETND, 0, CLKC_HBUS)>;
	#address-cells = <1>;
	#size-cells = <0>;
	channel = <0>;
	status = "disabled";
};
```

**Board devicetree** (`pb_rh850u2c_292pin_r7f702600afabb-c.dts`):

```dts
&etnf0 {
	pinctrl-0 = <&etnf0_default>;
	pinctrl-names = "default";
	local-mac-address = [74 90 50 12 34 56];
	mdio-interface = "shared";
	pma-filtered;
};

&ct25205 {
	plca-enable;
	plca-node-id = <0>;
	plca-node-count = <8>;
	plca-burst-count = <0>;
	plca-burst-timer = <128>;
	plca-to-timer = <32>;
};

&etnd0_mdio {
	pinctrl-0 = <&etnd0_mdio_default>;
	pinctrl-names = "default";

	eth_phy0: ethernet-phy@1f {
		compatible = "ethernet-phy";
		reg = <0x1f>;
		reset-gpios = <&ioport21 10 GPIO_ACTIVE_LOW>;
		reset-assert-duration-us = <1000>;
		reset-deassertion-timeout-ms = <10>;
		default-speeds = "10BASE Full-Duplex", "100BASE Full-Duplex";
		status = "disabled";
	};
};

&etnd0 {
	pinctrl-0 = <&etnd0_mii_default>;
	pinctrl-names = "default";
	phy-handle = <&eth_phy0>;
	phy-connection-type = "mii";
	local-mac-address = [74 90 50 54 53 4e];
};
```

**Board overlay to select ETND0** (`boards/renesas/pb_rh850u2c_292pin/dts/etnd.overlay`):

```dts
&etnf0 {
	status = "disabled";
};

&ct25205 {
	status = "disabled";
};

&ioport21 {
	status = "okay";
};

&etnd0_mdio {
	status = "okay";
};

&eth_phy0 {
	status = "okay";
};

&etnd0 {
	status = "okay";
};
```

---------------------------------------------------------------------------------

## 6. IAR Toolchain — Known Limitation

Zephyr's POSIX socket layer (`CONFIG_POSIX_API`) is **not supported** with the IAR toolchain on RH850/U2C. The following components are therefore **skipped** on this platform:

| Category | Affected Component | Status |
|----------|--------------------|--------|
| **Zephyr net/sockets samples** | All of `samples/net/sockets/*` (including `http_get`, `http_client`, `echo_server`, etc.) | Skipped — cannot build with IAR |
| **Third-party POSIX libraries** | Paho MQTT C client (`samples/net/mqtt_sn_publisher`) and any library depending on POSIX socket headers | Skipped — cannot build with IAR |
| **SNTP** | `samples/net/sntp` (Zephyr version dependent) | Skipped — may not build with IAR |
| **Socket API** | Customer code using `socket()`, `recv()`, `send()`, `close()`, `poll()`, `select()`, `fcntl()` | Not portable — requires Zephyr native BSD socket API |
| **Linux/POSIX code ports** | Customer code ported from Linux or other POSIX environments | Requires porting effort to Zephyr native socket API |

**Code optimization:** With the IAR toolchain, `samples/net/dhcpv4_client` crashes at runtime when built with the default `CONFIG_SIZE_OPTIMIZATIONS`. The board configuration files of this sample set `CONFIG_SPEED_OPTIMIZATIONS=y` as a workaround; keep this setting in applications based on this sample.

**Samples validated with IAR on RH850/U2C:**

- `samples/net/zperf`
- `samples/net/dhcpv4_client`

---------------------------------------------------------------------------------

## 7. Sample Application — `samples/net/zperf`

The [zperf](https://docs.zephyrproject.org/latest/samples/net/zperf/README.html) sample is an Ethernet network benchmark tool that measures upload and download throughput using TCP or UDP. It relies on DHCPv4 to obtain an IP address automatically.

**Board-specific files** (one `.conf` + `.overlay` pair per SoC, identical for all SoCs of this board):

- `samples/net/zperf/boards/pb_rh850u2c_292pin_r7f702600afabb-c.{conf,overlay}`
- `samples/net/zperf/boards/pb_rh850u2c_292pin_r7f702606afabb-c.{conf,overlay}`
- `samples/net/zperf/boards/pb_rh850u2c_292pin_r7f702613afabb-c.{conf,overlay}`
- `samples/net/zperf/boards/pb_rh850u2c_292pin_r7f702616afabb-c.{conf,overlay}`

**Build commands:**

```bash
# ETNF0 (10BASE-T1S)
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/net/zperf

# ETND0
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/net/zperf -- -DEXTRA_DTC_OVERLAY_FILE="etnd.overlay"
```

**Board config (`pb_rh850u2c_292pin_r7f702600afabb-c.conf`):**

```kconfig
CONFIG_NET_DHCPV4=y
CONFIG_NET_CONFIG_MY_IPV4_ADDR=""
CONFIG_NET_CONFIG_PEER_IPV4_ADDR=""
CONFIG_NET_IP_ADDR_CHECK=n
CONFIG_NET_STATISTICS=n
CONFIG_NET_IPV6=n
CONFIG_NET_PKT_RX_COUNT=40
CONFIG_NET_PKT_TX_COUNT=40
CONFIG_NET_BUF_RX_COUNT=48
CONFIG_NET_BUF_TX_COUNT=32
CONFIG_NET_BUF_DATA_SIZE=1536
CONFIG_NET_ZPERF_MAX_PACKET_SIZE=8760
CONFIG_NET_SOCKETS_SERVICE_STACK_SIZE=2048
CONFIG_SHELL_STACK_SIZE=3072
CONFIG_NET_TC_RX_COUNT=0
CONFIG_ETH_RENESAS_RH850_ETNF_RX_THREAD_STACK_SIZE=2048
CONFIG_ETH_RENESAS_RH850_ETND_RX_THREAD_STACK_SIZE=2048
CONFIG_NET_TC_TX_COUNT=0
CONFIG_NET_TCP_MAX_SEND_WINDOW_SIZE=30000
# The POSIX API does not build with the IAR RH850 C library
CONFIG_POSIX_API=n
```

**Board overlay (`pb_rh850u2c_292pin_r7f702600afabb-c.overlay`):**

```dts
&etnf0 {
	status = "okay";
};

&ct25205 {
	status = "okay";
};

&etnd0 {
	rxb0-num = <64>;
};
```

`rxb0-num = <64>` takes effect only when `etnd.overlay` is added and ETND0 is enabled.

### Expected Output — ETNF0 (10BASE-T1S)

After boot, the board acquires an IP via DHCPv4. Run zperf commands from the shell.

The results below are measured with a Raspberry Pi 5 as the iperf host, except where noted. Throughput depends on the host and the network setup.

**TCP Upload — `zperf tcp upload <server_ip> <port> <duration_s> <packet_size>`:**

Start an iperf server on the Pi 5 side to receive the uploaded data:

```bash
# Pi 5
iperf -s -p 5001 -i 1 -e
```

```
uart:~$ zperf tcp upload 192.168.10.1 5001 10 1460
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1460 bytes
Rate:         10 Kbps
Starting...
-
Upload completed!
Duration:     10.00 s
Num packets:  7587
Num errors:   0 (retry or fail)
Rate:         8.86 Mbps
```

**TCP Download — `zperf tcp download <port> [<bind_ip>]`:**

TCP Download is measured with both a Raspberry Pi 5 and a PC as the iperf host. With the Raspberry Pi 5, the throughput is below 1 Mbps; with a PC, it reaches about 9 Mbps.

*Raspberry Pi 5 as the iperf host:*

```
uart:~$ zperf tcp download 5001
New TCP session started.
TCP session ended
 Duration:    10.84 s
 rate:        725 Kbps
```

Run iperf on the Pi 5 side to push data to the board:

```bash
# Pi 5
iperf -c 192.168.10.11 -p 5001 -t 10 -i 1 -e
```

*PC as the iperf host:*

```
uart:~$ zperf tcp download 5001
New TCP session started.
TCP session ended
 Duration:    10.27 s
 rate:        9.28 Mbps
```

Run iperf on the PC side to push data to the board:

```bash
# PC
iperf -c 192.168.10.11 -p 5001 -t 10 -i 1 -e
```

**UDP Upload — `zperf udp upload <server_ip> <port> <duration_s> <packet_size> <rate>`:**

Start a UDP iperf server on the Pi 5 side to receive the uploaded data:

```bash
# Pi 5
iperf -s -u -p 5001 -l 1472 -i 1 -e
```

```
uart:~$ zperf udp upload 192.168.10.1 5001 10 1064 10M
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1064 bytes
Rate:         10.00 Mbps
Starting...
Rate:         10.00 Mbps
Packet duration 831 us
-
Upload completed!
Statistics:        server    (client)
Duration:          10.01 s   (10.00 s)
Num packets:       10858     (10858)
Num packets out order: 0
Num packets lost:  0
Jitter:            661 us
Rate:              9.23 Mbps    (9.24 Mbps)
```

**UDP Download — `zperf udp download <port> [<bind_ip>]`:**

```
uart:~$ zperf udp download 5001
New session started.
End of session!
 duration:           10.05 s
 received packets:   11066
 nb packets lost:    17
 nb packets outorder: 0
 jitter:             3.41 ms
 rate:               9.36 Mbps
```

Push data from the Pi 5 side to the board's UDP download session:

```bash
# Pi 5
iperf -c 192.168.10.11 -u -b 10m -p 5001 -l 1064 -t 10 -i 1 -e
```

### Expected Output — ETND0 (100BASE-TX)

After boot, the board acquires an IP via DHCPv4. Run zperf commands from the shell.

The results below are measured with a Raspberry Pi 5 as the iperf host. Throughput depends on the host and the network setup.

**TCP Upload — `zperf tcp upload <server_ip> <port> <duration_s> <packet_size>`:**

Start an iperf server on the Pi 5 side to receive the uploaded data:

```bash
# Pi 5
iperf -s -p 5001 -i 1 -e
```

```
uart:~$ zperf tcp upload 192.168.10.1 5001 10 8760
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  8760 bytes
Rate:         10 Kbps
Starting...
-
Upload completed!
Duration:     10.00 s
Num packets:  4671
Num errors:   0 (retry or fail)
Rate:         32.73 Mbps
```

**TCP Download — `zperf tcp download <port> [<bind_ip>]`:**

```
uart:~$ zperf tcp download 5001
TCP server started on port 5001
[00:02:22.997,000] <inf> net_zperf: Binding to 0.0.0.0
[00:02:22.997,000] <inf> net_zperf: Listening on port 5001
New TCP session started.
TCP session ended
 Duration:    10.02 s
 rate:        45.71 Mbps
```

Run iperf on the Pi 5 side to push data to the board:

```bash
# Pi 5
iperf -c 192.168.10.15 -p 5001 -t 10 -i 1 -e
```

**UDP Upload — `zperf udp upload <server_ip> <port> <duration_s> <packet_size> <rate>`:**

Start a UDP iperf server on the Pi 5 side to receive the uploaded data:

```bash
# Pi 5
iperf -s -u -p 5001 -l 1472 -i 1 -e
```

```
uart:~$ zperf udp upload 192.168.10.1 5001 10 1064 100M
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1064 bytes
Rate:         100.00 Mbps
Starting...
Rate:         100.00 Mbps
Packet duration 83 us
-
Upload completed!
Statistics:        server    (client)
Duration:          9.99 s    (10.00 s)
Num packets:       54276     (54276)
Num packets out order: 0
Num packets lost:  0
Jitter:            300 us
Rate:              46.20 Mbps    (46.19 Mbps)
```

**UDP Download — `zperf udp download <port> [<bind_ip>]`:**

```
uart:~$ zperf udp download 5001
UDP server started on port 5001
[00:03:11.928,000] <inf> net_zperf: Binding to 0.0.0.0
[00:03:11.928,000] <inf> net_zperf: Listening on port 5001
New session started.
End of session!
 duration:           10.01 s
 received packets:   81338
 nb packets lost:    0
 nb packets outorder: 0
 jitter:             463 us
 rate:               95.68 Mbps
```

Push data from the Pi 5 side to the board's UDP download session:

```bash
# Pi 5
iperf -c 192.168.10.15 -u -b 100m -p 5001 -l 1472 -t 10 -i 1 -e
```

---------------------------------------------------------------------------------

## 8. Sample Application — `samples/net/dhcpv4_client`

The [dhcpv4_client](https://docs.zephyrproject.org/latest/samples/net/dhcpv4_client/README.html) sample demonstrates automatic IPv4 address acquisition via DHCPv4.

**Board-specific files** (one `.conf` + `.overlay` pair per SoC, identical for all SoCs of this board):

- `samples/net/dhcpv4_client/boards/pb_rh850u2c_292pin_r7f702600afabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/pb_rh850u2c_292pin_r7f702606afabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/pb_rh850u2c_292pin_r7f702613afabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/pb_rh850u2c_292pin_r7f702616afabb-c.{conf,overlay}`

**Build commands:**

```bash
# ETNF0 (10BASE-T1S)
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/net/dhcpv4_client

# ETND0
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/net/dhcpv4_client -- -DEXTRA_DTC_OVERLAY_FILE="etnd.overlay"
```

**Board config (`pb_rh850u2c_292pin_r7f702600afabb-c.conf`):**

```kconfig
CONFIG_NET_L2_ETHERNET=y
# Workaround: the sample crashes with the default CONFIG_SIZE_OPTIMIZATIONS
CONFIG_SPEED_OPTIMIZATIONS=y
# The POSIX API does not build with the IAR RH850 C library
CONFIG_POSIX_API=n
```

**Board overlay (`pb_rh850u2c_292pin_r7f702600afabb-c.overlay`):**

```dts
&etnf0 {
	status = "okay";
};

&ct25205 {
	status = "okay";
};
```

### Expected Output — ETNF0 (10BASE-T1S)

```
[00:00:00.000,000] <inf> eth_renesas_etnf: ETNF0 10BASE-T1S driver initialized
[00:00:00.031,000] <inf> phy_renesas_ct25205: PHY CT25205 Initialized
[00:00:00.031,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.031,000] <inf> net_dhcpv4_client_sample: Start on ethernet@ff1d0000: index=1
[00:00:00.532,000] <inf> eth_renesas_etnf: Link UP — 10BASE-T1S half-duplex 10 Mbps
[00:00:00.534,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:00.545,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:00.545,000] <inf> net_dhcpv4: Received: 192.168.10.11
[00:00:00.545,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.10.11
[00:00:00.545,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:00.545,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.10.1
[00:00:00.545,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

### Expected Output — ETND0 (100BASE-TX)

```
[00:00:00.012,000] <inf> phy_mii: PHY (31) ID 0
[00:00:00.012,000] <inf> eth_renesas_etnd: ETND 10/100 TSN driver initialized
[00:00:00.012,000] <inf> eth_renesas_etnd: Link DOWN
[00:00:00.012,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.012,000] <inf> net_dhcpv4_client_sample: Start on ethernet@ff940000: index=1
[00:00:01.527,000] <inf> phy_mii: PHY (31) Link speed 100 Mb, full duplex
[00:00:01.527,000] <inf> eth_renesas_etnd: Link UP
[00:00:02.309,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:02.319,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:02.319,000] <inf> net_dhcpv4: Received: 192.168.10.15
[00:00:02.319,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.10.15
[00:00:02.319,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:02.319,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.10.1
[00:00:02.319,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

> **Note:** The warning `DHCP server provided more DNS servers than can be saved` depends on the DHCP server configuration and does not affect the sample.

---------------------------------------------------------------------------------

<<<<<<< HEAD

=======
>>>>>>> 3362d0d (Update RH850 documents: fix mistakes and add PSI5, SENT and I2S)
# ADC Sample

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

* [adc_dt](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_dt/README.html) (`samples/drivers/adc/adc_dt`)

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

* [adc_sequence](https://docs.zephyrproject.org/latest/samples/drivers/adc/adc_sequence/README.html) (`samples/drivers/adc/adc_sequence`)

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

# PWM Sample

## 1. Hardware Configuration

### Required Connections
Only the pins wired on the board are configured:
| Signal | Port Pin | Alternate Function | Board Pin | Description |
|--------|----------|--------------------|-----------|-------------|
| TAUD0O1 | P17_1 | ALT_OUT11 | CN13_41 | PWM Output Function |
| TAUD0O2 | P17_2 | ALT_OUT11 | CN13_42 | PWM Output Function |
| TAUD0I6 | P06_6 | ALT_IN7 | CN15_32 | PWM Capture Function, connect to P17_1 (CN13_41)|

**Note:** Pins with `renesas,direct-control` property set require direct control register configuration.

## 2. DTS Node Reference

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

## 3. Sample Application — `samples/basic/blinky_pwm`

The [PWM Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky_pwm/README.html) sample is an LED using the PWM API. It generates a PWM signal with a 50% duty cycle and periodically changes the PWM frequency. The board devicetree provides both normal (PWM_POLARITY_NORMAL) and inverted (PWM_POLARITY_INVERTED) polarity configurations. Since the standard Zephyr blinky_pwm sample uses only one PWM LED configuration during execution, normal polarity is used by default, while inverted polarity can be selected separately for validation.

**Build commands:**
```bash
west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c ./samples/basic/blinky_pwm
```


# RTC Sample

The RH850 MCU U2x RTC driver (`drivers/rtc/rtc_renesas_rh850.c`) provides calendar, alarm and update-callback functions through the Zephyr RTC API. The instructions below cover the regular PB targets in the [Support Board List](https://github.com/renesas/zephyr/wiki/Renesas-RH850-Zephyr-Support#supported-board-list).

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

# PSI5 Sample

The PSI5 (Peripheral Sensor Interface 5) driver (`drivers/psi5/psi5_renesas_rh850.c`) receives sensor data frames and serial messages and transmits sync/data frames through the PSI5 API (`include/zephyr/drivers/psi5/psi5.h`). The sample and test overlays enable channel 0 of PSI50 (sync pulse period 500 us, 125 kbit/s receive rate, receive slot 0 with 10 data bits and parity).

## PSI5 Hardware Connection

| Signal | I/O Pin | Alternate Function |
| ------ | ------- | ------------------ |
| PSI50TX | P10_13 | ALT_OUT6 |
| PSI50RX | P10_14 | ALT_IN6 |

The pins are selected by `psi50_default` in the overlays of `samples/drivers/psi5` and `tests/drivers/psi5`. The board connector pins are not described in the source; refer to the board manual.

## PSI5 Samples

* **psi5** (`samples/drivers/psi5`): Register the receive callbacks, start the sync pulses and transmit a long frame (data `0x1234`) on channel 0.

  * Hardware configuration: a PSI5 sensor must be connected to the PSI50 pins above (the sample uses the `psi5-0` alias).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/psi5
    ```

  * Output format: `Transmitted data on channel 0` after each transmission, and `Received a frame on channel 0, ...` for each received frame.

## PSI5 zTests

* **zTest psi5_api** (`tests/drivers/psi5/psi5_api`): Verify sync start/stop, receive callback registration and transmit with and without callback.

  * Hardware configuration: no sensor is required by the test source.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/psi5/psi5_api
    ```

* **zTest psi5_rx** (`tests/drivers/psi5/psi5_rx`): Receive Manchester-coded PSI5 frames generated by a test-only sensor emulator.

  * Hardware configuration: wire **P22_0** (emulator output) to **P10_14** (PSI50RX).
  * Build commands (synchronous data frame, asynchronous serial message, asynchronous data frame):

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/psi5/psi5_rx
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/psi5/psi5_rx -- -DEXTRA_DTC_OVERLAY_FILE="async.overlay;smc.overlay"
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/psi5/psi5_rx -- -DEXTRA_DTC_OVERLAY_FILE="async.overlay"
    ```

---------------------------------------------------------------------------------

# SENT Sample

The SENT (Single Edge Nibble Transmission) driver (`drivers/sent/sent_renesas_rh850.c`) receives SENT frames through the SENT API (`include/zephyr/drivers/sent/sent.h`). The sample overlay enables channel 0 of SENT1 (6 data nibbles, 3 us clock tick, enhanced serial slow-message format, successive calibration pulse method 2).

## SENT Hardware Connection

| Signal | I/O Pin | Alternate Function |
| ------ | ------- | ------------------ |
| SENT1 RX | P02_13 | ALT_IN2 |

The pin is selected by `sent1_default` in the board pinctrl. The board connector pin is not described in the source; refer to the board manual.

## SENT Samples

* **sent** (`samples/drivers/sent`): Receive SENT frames on SENT1.

  * Hardware configuration: a SENT sensor must be connected to the SENT1 RX pin above (the sample uses the `sent0` alias).
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/sent
    ```

## SENT zTests

The emulator tests generate SENT waveforms with TAUD0 (channel 1 output, **P17_1**), so no sensor is needed. Wire **P17_1** (TAUD0O1) to the **P02_13** (SENT1 RX) pin and connect the board GND to the emulator GND.

* **zTest sent_emu** (`tests/drivers/sent/sent_emu`): Receive enhanced-serial SENT frames with CPU data transfer.
* **zTest sent_emu_dma** (`tests/drivers/sent/sent_emu_dma`): The same test with DMA data transfer.
* **zTest sent_emu_feature_test** (`tests/drivers/sent/sent_emu_feature_test`): Pause pulse (variable and fixed length), Fast Channel CRC (recommended and legacy), calibration pulse error recovery and multi-channel variants; the variants are listed in `tests.yaml`.

  * Build commands:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/sent/sent_emu
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/sent/sent_emu_dma
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/sent/sent_emu_feature_test
    ```

---------------------------------------------------------------------------------

# I2S Sample

The I2S driver (`drivers/i2s/i2s_renesas_rh850_ssif.c`) uses the Serial Sound Interface (SSIF). The SoC provides two full-duplex units (`ssif0`, `ssif1`); the samples and tests below use `ssif0`. The audio clock is generated by TAUD0 channel 1 (TAUD0O1, **P17_1**) through a `pwm-clock` node: 11.2896 MHz for the `output` sample and the tests, and 6.153846 MHz for the `i2s_codec` sample.

## I2S Hardware Connection

`ssif0_default` configures these pins: **P21_0**, **P21_1** and **P21_3** (outputs) and **P20_0** and **P20_12** (inputs). The assignment of the I2S signals to these pins and the board connectors are not described in the source; refer to the hardware manual and the board manual.

## I2S Samples

* **output** (`samples/drivers/i2s/output`): Send an audio stream on `ssif0` (`i2s-tx` alias).

  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/i2s/output
    ```

* **i2s_codec** (`samples/drivers/i2s/i2s_codec`): Play a tone through a WM8960 audio codec (I2C address `0x1a` on IIC1, 24 MHz master clock, 8 kHz sample rate, 16-bit samples).

  * Hardware configuration: connect a WM8960 codec to the `ssif0` pins and to IIC1.
  * Build command:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c samples/drivers/i2s/i2s_codec
    ```

## I2S zTests

* **zTest i2s_api** (`tests/drivers/i2s/i2s_api`) and **zTest i2s_speed** (`tests/drivers/i2s/i2s_speed`): both directions of `ssif0` are tested with GPIO loopback (`CONFIG_I2S_TEST_USE_GPIO_LOOPBACK=y`), so the I2S data output pin must be wired to the I2S data input pin.

  * Build commands:

    ```bash
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/i2s/i2s_api
    west build -p always -b pb_rh850u2c_292pin/r7f702600afabb-c tests/drivers/i2s/i2s_speed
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
