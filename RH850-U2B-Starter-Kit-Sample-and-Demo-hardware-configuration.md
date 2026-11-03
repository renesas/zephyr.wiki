Hardware connection, CANFD and Ethernet samples and tests for the RH850/U2B Starter Kit (`y_ask_rh850u2b`).

Refer to [RH850 build and flash guidance](https://github.com/renesas/zephyr/wiki/Renesas-RH850-Zephyr-Support#build-and-flash-guideline) for the toolchain and flashing commands. Follow the starter-kit manual for power, option-byte, debugger and UART setup.

# Table of contents

- [Table of contents](#table-of-contents)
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
- [Ethernet Sample](#ethernet-sample)
  - [1. Hardware Configuration — Ethernet TSN (ETND)](#1-hardware-configuration--ethernet-tsn-etnd)
  - [2. Driver Kconfig Parameters](#2-driver-kconfig-parameters)
  - [3. DTS Node Reference](#3-dts-node-reference)
  - [4. IAR Toolchain — Known Limitation](#4-iar-toolchain--known-limitation)
  - [5. Sample Application — `samples/net/zperf`](#5-sample-application--samplesnetzperf)
  - [6. Sample Application — `samples/net/dhcpv4_client`](#6-sample-application--samplesnetdhcpv4_client)

---------------------------------------------------------------------------------

# CANFD Sample

The RH850 U2B CANFD driver supports Classical CAN and CAN FD frames through the Zephyr CAN API. This board enables CANFD0 and CANFD6 in its board DTS. `zephyr,canbus` selects CANFD0 by default for the sample and test commands below.

Normal and internal-loopback modes are supported. CAN FD and manual bus-off recovery are enabled through their corresponding Kconfig options.

The current integration supports multiple channels, per-channel receive FIFOs and acceptance filters, and hardware priority TX Queues with TX History for transmit completion tracking. The TX queue depth defaults to 8 pending frames per channel and can be configured from 3 to 16 with `CONFIG_CAN_RENESAS_RH850_TX_QUEUE_DEPTH`.

## CANFD Hardware Connection

The table lists the MCU pins selected by this board's default CAN channel pinctrl configuration.

| Board | Default Channel | MCU TX I/O Pin | MCU RX I/O Pin |
| ----- | --------------- | ------------- | ------------- |
| RH850/U2B Starter Kit | CANFD0 | P02_0 | P02_2 |
| RH850/U2B Starter Kit | CANFD6 | P02_6 | P02_5 |

The sample and test commands below use CANFD0 by default. To select CANFD6 for a CAN sample, set `zephyr,canbus = &canfd6;` in a board overlay before building. The pins in the table are MCU pins. The CAN channels are already wired to the on-board transceivers, so no MCU-to-transceiver jumper wiring is required. For external communication, connect the board CANH, CANL and GND signals to the peer CAN node or PCAN adapter.

**Connection to another CANFD node or a PCAN adapter**

Connect CANH to CANH, CANL to CANL and the reference ground, with 120-ohm termination at both bus ends. Use the CANH/CANL signals on the transceiver side of the board.

Connect the PCAN adapter to the host PC by USB. Use [PCAN-View for the babbling sample](#babbling-sample), or run the [host test with Twister](#host-test) and its python-can configuration.

Use CANFD-capable transceivers and a matching bitrate on both ends. The nominal bitrate defaults to 125 kbit/s; the FD data-phase bitrate defaults to 1 Mbit/s when FD support is enabled.

## CANFD Samples

The following examples use `y_ask_rh850u2b/r7f70254xafabb-c`.

Supported SoC variants: `r7f70255xfabb-c`, `r7f70255xafabb-c`, `r7f70255xbfabb-c`, `r7f70254xfabb-c`, `r7f70254xafabb-c`. Replace the SoC part of the `-b` or `-p` target as needed.

### Counter Sample

(`samples/drivers/can/counter`): Send standard-ID LED messages and extended-ID counter messages.

  * Hardware configuration: internal loopback is enabled by default (`CONFIG_LOOPBACK_MODE=y`); no external peer is required. This sample uses Classical CAN frames on the CANFD controller. For external communication, add `-- -DCONFIG_LOOPBACK_MODE=n` to the build command and use the connection above.
  * Build and flash:

    ```bash
    west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c samples/drivers/can/counter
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
    west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c samples/drivers/can/babbling -- -DCONFIG_SAMPLE_CAN_BABBLING_FD_MODE=y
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
    west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c tests/drivers/can/api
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
    west twister -v --short-build-path -p y_ask_rh850u2b/r7f70254xafabb-c --device-testing --device-serial COM9 -X can:pcan -T tests/drivers/can/host/ --west-flash="--tool-opt=-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"
    ```

    Replace `COM9` with the board's actual serial port if needed. Confirm that `drivers.can.host` passes in the final Twister/pytest results. A successful build alone is not an executed host-test result.

### Shell Test

(`tests/drivers/can/shell`): Verify CAN shell command behavior using `zephyr,fake-can`.

  * Hardware configuration: no external connection; this test does not validate physical CANFD communication.
  * Build command:

    ```bash
    west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c tests/drivers/can/shell
    ```

### Timing Test

(`tests/drivers/can/timing`): Verify nominal and FD data-phase bit-timing calculations.

  * Hardware configuration: no external peer is required.
  * Build command:

    ```bash
    west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c tests/drivers/can/timing
    ```

For the standalone API, shell and timing tests, flash the required image with `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"` after its build. Use the Twister command above to build, flash and execute the host test.

---------------------------------------------------------------------------------

# Ethernet Sample

RH850/U2B provides the Ethernet TSN MAC (ETND0). It is available on all SoCs of this board (r7f70254xafabb-c, r7f70254xfabb-c, r7f70255xafabb-c, r7f70255xbfabb-c, r7f70255xfabb-c). ETND0, the MDIO bus and the PHY are disabled in the board devicetree; the sample board overlays enable them.

## 1. Hardware Configuration — Ethernet TSN (ETND)

### Board

- [RH850/U2B Starter Kit](https://www.renesas.com/en/design-resources/boards-kits/y-ask-rh850u2b) (`y_ask_rh850u2b`)
- On-board LAN8700 PHY (10/100 Mbps), connected over RMII to **ETND0**

### Required Connections — ETND0 Pin Mapping

The board wires ETND0 to the PHY over RMII:

| Signal | Port Pin | Alternate Function | Direction |
|--------|----------|--------------------|-----------|
| ETH0_RMII_TXD0 | PORT_11 pin 8 | ALT_OUT4 | Output |
| ETH0_RMII_TXD1 | PORT_11 pin 9 | ALT_OUT4 | Output |
| ETH0_RMII_TX_EN | PORT_11 pin 0 | ALT_OUT4 | Output |
| ETH0_RMII_RXD0 | PORT_11 pin 3 | ALT_IN5 | Input |
| ETH0_RMII_RXD1 | PORT_11 pin 2 | ALT_IN5 | Input |
| ETH0_MII_TX_CLK | PORT_11 pin 4 | ALT_IN5 | Input |
| ETH0_RMII_ER | PORT_11 pin 6 | ALT_IN6 | Input |
| ETH0_RMII_RX_DV | PORT_11 pin 7 | ALT_IN4 | Input |

### MDIO (GPIO bit-bang)

The board wires the PHY management interface to P25_5 and P25_6, which have no ETND MDIO function. The PHY is therefore on a GPIO bit-banged MDIO bus (`zephyr,mdio-gpio`), not on the ETND MDIO controller:

| Signal | Port Pin | Mode |
|--------|----------|------|
| MDC | P25_5 | GPIO |
| MDIO | P25_6 | GPIO |

### PHY Reset Pin

| Signal | Port Pin |
|--------|----------|
| PHY reset (active low) | P10_8 |

### Board Connection

Connect the board's 100BASE-TX Ethernet port to the network with an Ethernet cable.

### PHY Configuration

| Parameter | Value |
|-----------|-------|
| PHY Type | LAN8700 (generic `ethernet-phy` driver) |
| PHY Address | `0x1f` (31) |
| Connection | RMII |
| MDIO bus | GPIO bit-bang (`mdio_gpio`, P25_5/P25_6) |
| Supported speeds | 10BASE / 100BASE, full duplex (auto-negotiation) |
| MAC address | `74:90:50:54:53:4e` (board default) |

---------------------------------------------------------------------------------

## 2. Driver Kconfig Parameters

**ETND (`drivers/ethernet/Kconfig.renesas_rh850`):**

| Config Symbol | Default | Description |
|---------------|---------|-------------|
| `CONFIG_ETH_RENESAS_RH850_ETND` | y (auto, when `etnd0` is enabled) | Renesas RH850 Ethernet TSN MAC driver |
| `CONFIG_ETH_RENESAS_RH850_ETND_RX_THREAD_STACK_SIZE` | 1600 | RX thread stack size (bytes) |
| `CONFIG_ETH_RENESAS_RH850_ETND_RX_THREAD_PRIORITY` | 2 | RX thread cooperative priority |
| `CONFIG_ETH_RENESAS_RH850_ETND_USE_ZEROCOPY` | y | Zero-copy TX/RX mode |
| `CONFIG_ETH_RENESAS_RH850_ETND_ADDR_FILTER` | n | Destination address filter table, from the `zephyr,mac-address-filter` devicetree property |

**MDIO (`drivers/ethernet/mdio/Kconfig.gpio`):**

| Config Symbol | Default | Description |
|---------------|---------|-------------|
| `CONFIG_MDIO_GPIO` | y (auto, when `mdio_gpio` is enabled) | GPIO bit-bang MDIO controller driver |

**Buffer counts** are devicetree properties of the `etnd0` node:

| Property | Default | Range | Description |
|----------|---------|-------|-------------|
| `txb0-num` | 8 | 1–64 | TX buffer count of queue 0 |
| `rxb0-num` | 8 | 1–64 | RX buffer count of queue 0 |
| `txq0-max-frame-size` | 1518 | 64–4095 | Maximum TX frame size |
| `rxq0-max-frame-size` | 1514 | 64–4095 | Maximum RX frame size, FCS excluded (set 1518 with `CONFIG_NET_VLAN`) |

---------------------------------------------------------------------------------

## 3. DTS Node Reference

The SoC devicetree only contains the SoC settings; the board devicetree adds pins, MAC address, MDIO bus and PHY settings.

**SoC devicetree** (`dts/rh850/renesas/rh850u2b/r7f70255.dtsi`):

```dts
etnd0: ethernet@ff940000 {
	compatible = "renesas,rh850-ethernet-etnd";
	reg = <0xff940000 0xc1c>;
	interrupts = <708 0>;
	interrupt-parent = <&intc2>;
	interrupt-names = "data";
	clocks = <&cgc RH850_PCLK(ETN, 0, CLKC_HBUS)>;
	channel = <0>;
	status = "disabled";
};
```

**Board devicetree** (`y_ask_rh850u2b_r7f70254xafabb-c.dts`):

```dts
/ {
	mdio_gpio: mdio {
		compatible = "zephyr,mdio-gpio";
		mdc-gpios = <&ioport25 5 GPIO_ACTIVE_HIGH>;
		mdio-gpios = <&ioport25 6 GPIO_ACTIVE_HIGH>;
		#address-cells = <1>;
		#size-cells = <0>;
		status = "disabled";

		eth_phy0: ethernet-phy@1f {
			compatible = "ethernet-phy";
			reg = <0x1f>;
			reset-gpios = <&ioport10 8 GPIO_ACTIVE_LOW>;
			reset-assert-duration-us = <1000>;
			reset-deassertion-timeout-ms = <10>;
			default-speeds = "10BASE Full-Duplex", "100BASE Full-Duplex";
			status = "disabled";
		};
	};
};

&ioport25 {
	status = "okay";
};

&etnd0 {
	pinctrl-0 = <&etnd0_rmii_default>;
	pinctrl-names = "default";
	phy-handle = <&eth_phy0>;
	phy-connection-type = "rmii";
	local-mac-address = [74 90 50 54 53 4e];
};
```

---------------------------------------------------------------------------------

## 4. IAR Toolchain — Known Limitation

Zephyr's POSIX socket layer (`CONFIG_POSIX_API`) is **not supported** with the IAR toolchain on RH850/U2B. The following components are therefore **skipped** on this platform:

| Category | Affected Component | Status |
|----------|--------------------|--------|
| **Zephyr net/sockets samples** | All of `samples/net/sockets/*` (including `http_get`, `http_client`, `echo_server`, etc.) | Skipped — cannot build with IAR |
| **Third-party POSIX libraries** | Paho MQTT C client (`samples/net/mqtt_sn_publisher`) and any library depending on POSIX socket headers | Skipped — cannot build with IAR |
| **SNTP** | `samples/net/sntp` (Zephyr version dependent) | Skipped — may not build with IAR |
| **Socket API** | Customer code using `socket()`, `recv()`, `send()`, `close()`, `poll()`, `select()`, `fcntl()` | Not portable — requires Zephyr native BSD socket API |
| **Linux/POSIX code ports** | Customer code ported from Linux or other POSIX environments | Requires porting effort to Zephyr native socket API |

**Code optimization:** With the IAR toolchain, `samples/net/dhcpv4_client` crashes at runtime when built with the default `CONFIG_SIZE_OPTIMIZATIONS`. The board configuration files of this sample set `CONFIG_SPEED_OPTIMIZATIONS=y` as a workaround; keep this setting in applications based on this sample.

**Samples validated with IAR on RH850/U2B:**

- `samples/net/zperf`
- `samples/net/dhcpv4_client`

---------------------------------------------------------------------------------

## 5. Sample Application — `samples/net/zperf`

The [zperf](https://docs.zephyrproject.org/latest/samples/net/zperf/README.html) sample is an Ethernet network benchmark tool that measures upload and download throughput using TCP or UDP. It relies on DHCPv4 to obtain an IP address automatically.

**Board-specific files** (one `.conf` + `.overlay` pair per SoC, identical for all SoCs of this board):

- `samples/net/zperf/boards/y_ask_rh850u2b_r7f70254xafabb-c.{conf,overlay}`
- `samples/net/zperf/boards/y_ask_rh850u2b_r7f70254xfabb-c.{conf,overlay}`
- `samples/net/zperf/boards/y_ask_rh850u2b_r7f70255xafabb-c.{conf,overlay}`
- `samples/net/zperf/boards/y_ask_rh850u2b_r7f70255xbfabb-c.{conf,overlay}`
- `samples/net/zperf/boards/y_ask_rh850u2b_r7f70255xfabb-c.{conf,overlay}`

**Build command:**

```bash
west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c samples/net/zperf
```

**Board config (`y_ask_rh850u2b_r7f70254xafabb-c.conf`):**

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
CONFIG_ETH_RENESAS_RH850_ETND_RX_THREAD_STACK_SIZE=2048
CONFIG_NET_TC_TX_COUNT=0
CONFIG_NET_TCP_MAX_SEND_WINDOW_SIZE=30000
# The POSIX API does not build with the IAR RH850 C library
CONFIG_POSIX_API=n
```

**Board overlay (`y_ask_rh850u2b_r7f70254xafabb-c.overlay`):**

```dts
&mdio_gpio {
	status = "okay";
};

&eth_phy0 {
	status = "okay";
};

&etnd0 {
	rxb0-num = <64>;
	status = "okay";
};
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
Num packets:  10678
Num errors:   0 (retry or fail)
Rate:         74.83 Mbps
```

**TCP Download — `zperf tcp download <port> [<bind_ip>]`:**

```
uart:~$ zperf tcp download 5001
New TCP session started.
TCP session ended
 Duration:    10.01 s
 rate:        94.62 Mbps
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
Num packets:       110551    (110551)
Num packets out order: 0
Num packets lost:  0
Jitter:            148 us
Rate:              94.10 Mbps    (94.10 Mbps)
```

**UDP Download — `zperf udp download <port> [<bind_ip>]`:**

```
uart:~$ zperf udp download 5001
New session started.
End of session!
 duration:           10.00 s
 received packets:   110689
 nb packets lost:    0
 nb packets outorder: 0
 jitter:             348 us
 rate:               94.15 Mbps
```

Push data from the Pi 5 side to the board's UDP download session:

```bash
# Pi 5
iperf -c 192.168.10.15 -u -b 100m -p 5001 -l 1064 -t 10 -i 1 -e
```

---------------------------------------------------------------------------------

## 6. Sample Application — `samples/net/dhcpv4_client`

The [dhcpv4_client](https://docs.zephyrproject.org/latest/samples/net/dhcpv4_client/README.html) sample demonstrates automatic IPv4 address acquisition via DHCPv4.

**Board-specific files** (one `.conf` + `.overlay` pair per SoC, identical for all SoCs of this board):

- `samples/net/dhcpv4_client/boards/y_ask_rh850u2b_r7f70254xafabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/y_ask_rh850u2b_r7f70254xfabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/y_ask_rh850u2b_r7f70255xafabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/y_ask_rh850u2b_r7f70255xbfabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/y_ask_rh850u2b_r7f70255xfabb-c.{conf,overlay}`

**Build command:**

```bash
west build -p always -b y_ask_rh850u2b/r7f70254xafabb-c samples/net/dhcpv4_client
```

**Board config (`y_ask_rh850u2b_r7f70254xafabb-c.conf`):**

```kconfig
CONFIG_NET_L2_ETHERNET=y
# Workaround: the sample crashes with the default CONFIG_SIZE_OPTIMIZATIONS
CONFIG_SPEED_OPTIMIZATIONS=y
# The POSIX API does not build with the IAR RH850 C library
CONFIG_POSIX_API=n
```

**Board overlay (`y_ask_rh850u2b_r7f70254xafabb-c.overlay`):**

```dts
&mdio_gpio {
	status = "okay";
};

&eth_phy0 {
	status = "okay";
};

&etnd0 {
	status = "okay";
};
```

### Expected Output — ETND0 (100BASE-TX)

```
[00:00:00.012,000] <inf> phy_mii: PHY (31) ID 7C0C4
[00:00:00.013,000] <inf> eth_renesas_etnd: ETND 10/100 TSN driver initialized
[00:00:00.013,000] <inf> eth_renesas_etnd: Link DOWN
[00:00:00.013,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.013,000] <inf> net_dhcpv4_client_sample: Start on ethernet@ff940000: index=1
[00:00:01.521,000] <inf> phy_mii: PHY (31) Link speed 100 Mb, full duplex
[00:00:01.521,000] <inf> eth_renesas_etnd: Link UP
[00:00:01.834,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:01.844,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:01.844,000] <inf> net_dhcpv4: Received: 192.168.10.15
[00:00:01.844,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.10.15
[00:00:01.844,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:01.844,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.10.1
[00:00:01.844,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

> **Note:** The warning `DHCP server provided more DNS servers than can be saved` depends on the DHCP server configuration and does not affect the sample.
