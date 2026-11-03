Hardware connection, CANFD and Ethernet samples and tests for the RH850/U2C Starter Kit (`y_ask_rh850u2c`).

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
  - [1. Ethernet Interfaces and Selection](#1-ethernet-interfaces-and-selection)
  - [2. Hardware Configuration — Ethernet T1S (ETNF)](#2-hardware-configuration--ethernet-t1s-etnf)
  - [3. Hardware Configuration — Ethernet TSN (ETND)](#3-hardware-configuration--ethernet-tsn-etnd)
  - [4. Driver Kconfig Parameters](#4-driver-kconfig-parameters)
  - [5. DTS Node Reference](#5-dts-node-reference)
  - [6. IAR Toolchain — Known Limitation](#6-iar-toolchain--known-limitation)
  - [7. Sample Application — `samples/net/zperf`](#7-sample-application--samplesnetzperf)
  - [8. Sample Application — `samples/net/dhcpv4_client`](#8-sample-application--samplesnetdhcpv4_client)

---------------------------------------------------------------------------------

# CANFD Sample

The RH850 U2C CANFD driver supports Classical CAN and CAN FD frames through the Zephyr CAN API. This board enables CANFD2 and CANFD1 in its board DTS. `zephyr,canbus` selects CANFD2 by default for the sample and test commands below.

Normal and internal-loopback modes are supported. CAN FD and manual bus-off recovery are enabled through their corresponding Kconfig options.

The current integration supports multiple channels, per-channel receive FIFOs and acceptance filters, and hardware priority TX Queues with TX History for transmit completion tracking. The TX queue depth defaults to 8 pending frames per channel and can be configured from 3 to 16 with `CONFIG_CAN_RENESAS_RH850_TX_QUEUE_DEPTH`.

## CANFD Hardware Connection

The table lists the MCU pins selected by this board's default CAN channel pinctrl configuration.

| Board | Default Channel | MCU TX I/O Pin | MCU RX I/O Pin |
| ----- | --------------- | ------------- | ------------- |
| RH850/U2C Starter Kit | CANFD2 | P06_0 | P06_1 |
| RH850/U2C Starter Kit | CANFD1 | P06_3 | P06_2 |

The sample and test commands below use CANFD2 by default. To select CANFD1 for a CAN sample, set `zephyr,canbus = &canfd1;` in a board overlay before building. The pins in the table are MCU pins. The CAN channels are already wired to the on-board transceivers, so no MCU-to-transceiver jumper wiring is required. For external communication, connect the board CANH, CANL and GND signals to the peer CAN node or PCAN adapter.

**Connection to another CANFD node or a PCAN adapter**

Connect CANH to CANH, CANL to CANL and the reference ground, with 120-ohm termination at both bus ends. Use the CANH/CANL signals on the transceiver side of the board.

Connect the PCAN adapter to the host PC by USB. Use [PCAN-View for the babbling sample](#babbling-sample), or run the [host test with Twister](#host-test) and its python-can configuration.

Use CANFD-capable transceivers and a matching bitrate on both ends. The nominal bitrate defaults to 125 kbit/s; the FD data-phase bitrate defaults to 1 Mbit/s when FD support is enabled.

## CANFD Samples

The following examples use `y_ask_rh850u2c/r7f702600afabb-c`.

Supported SoC variants: `r7f702600afabb-c`, `r7f702606afabb-c`. Replace the SoC part of the `-b` or `-p` target as needed.

### Counter Sample

(`samples/drivers/can/counter`): Send standard-ID LED messages and extended-ID counter messages.

  * Hardware configuration: internal loopback is enabled by default (`CONFIG_LOOPBACK_MODE=y`); no external peer is required. This sample uses Classical CAN frames on the CANFD controller. For external communication, add `-- -DCONFIG_LOOPBACK_MODE=n` to the build command and use the connection above.
  * Build and flash:

    ```bash
    west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/drivers/can/counter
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
    west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/drivers/can/babbling -- -DCONFIG_SAMPLE_CAN_BABBLING_FD_MODE=y
    west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"
    ```

  * PCAN-View setup and verification:

    1. Install the PCAN adapter driver and open PCAN-View. Select the adapter channel connected to the board, for example the channel corresponding to `PCAN_USBBUS1`.
    2. Enable CAN FD and set the nominal bitrate to **125 kbit/s** and the data-phase bitrate to **1 Mbit/s**. For custom timing, use an 80 MHz clock; nominal BRP/TSEG1/TSEG2/SJW = `40/13/2/1`, data BRP/TSEG1/TSEG2/SJW = `4/14/5/1`.
    3. Leave **Listen-Only** disabled so the adapter can acknowledge the board's frames. Allow standard 11-bit ID `0x010` through the receive filter and connect to the channel.
    4. Start or reset the board with the babbling image. In PCAN-View, open **Receive / Transmit** and check the **Receive** list. The **CAN-ID** should show **`010` in hexadecimal (`0x010`)**, and its **Count** should keep increasing as frames arrive continuously. The frame type should indicate CAN FD for the build command above.
    5. If the board defines `sw0`, pressing that button stops transmission and the received-frame count stops increasing.

    PCAN-View normally groups repeated frames in one receive row; an increasing Count is the confirmation of continuous transmission. See the [PCAN-USB FD manual, PCAN-View section](https://www.peak-system.com/produktcd/Pdf/English/PCAN-USB-FD_UserMan_eng.pdf) for the connection dialog and receive-table fields.

  * Expected startup output for CANFD2:

    ```text
    babbling on canfd2 with standard (11-bit) CAN ID 0x010, RTR 0, CAN FD 1
    ```

## CANFD Tests

### API Test

(`tests/drivers/can/api`): Verify controller APIs, filters, Classical CAN and FD frame exchange, and mode changes.

  * Hardware configuration: frame exchange uses internal loopback; no external peer is required.
  * Build command:

    ```bash
    west build -p always -b y_ask_rh850u2c/r7f702600afabb-c tests/drivers/can/api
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
    west twister -v --short-build-path -p y_ask_rh850u2c/r7f702600afabb-c --device-testing --device-serial COM9 -X can:pcan -T tests/drivers/can/host/ --west-flash="--tool-opt=-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"
    ```

    Replace `COM9` with the board's actual serial port if needed. Confirm that `drivers.can.host` passes in the final Twister/pytest results. A successful build alone is not an executed host-test result.

### Shell Test

(`tests/drivers/can/shell`): Verify CAN shell command behavior using `zephyr,fake-can`.

  * Hardware configuration: no external connection; this test does not validate physical CANFD communication.
  * Build command:

    ```bash
    west build -p always -b y_ask_rh850u2c/r7f702600afabb-c tests/drivers/can/shell
    ```

### Timing Test

(`tests/drivers/can/timing`): Verify nominal and FD data-phase bit-timing calculations.

  * Hardware configuration: no external peer is required.
  * Build command:

    ```bash
    west build -p always -b y_ask_rh850u2c/r7f702600afabb-c tests/drivers/can/timing
    ```

For the standalone API, shell and timing tests, flash the required image with `west flash -- --tool-opt="-auth id FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF -osc 20"` after its build. Use the Twister command above to build, flash and execute the host test.

---------------------------------------------------------------------------------

# Ethernet Sample

## 1. Ethernet Interfaces and Selection

RH850/U2C provides two Ethernet MACs:

| MAC | Interface | PHY | SoC |
|-----|-----------|-----|-----|
| ETNF0 (Ethernet T1S) | 10BASE-T1S, half duplex, PLCA | CT25205, integrated (MDIO address 31) | r7f702600afabb-c, r7f702606afabb-c |
| ETND0 (Ethernet TSN) | 10/100 Mbps MII | On-board LAN8700 (MDIO address `0x1f`) | r7f702600afabb-c, r7f702606afabb-c |

Only one Ethernet interface is used at a time. ETNF0 is the default interface of the sample board files; ETND0 is selected with the board overlay `etnd.overlay`.

All Ethernet nodes are disabled in the board devicetree; the sample board overlays enable the interface.

**Selecting ETND0:**

The board provides `boards/renesas/y_ask_rh850u2c/dts/etnd.overlay`. It disables ETNF0 and enables ETND0, its MDIO controller and the PHY, so ETND0 becomes the only network interface:

```bash
west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/net/zperf -- -DEXTRA_DTC_OVERLAY_FILE="etnd.overlay"
```

---------------------------------------------------------------------------------

## 2. Hardware Configuration — Ethernet T1S (ETNF)

### Board

- [RH850/U2C Starter Kit](https://www.renesas.com/en/design-resources/boards-kits/y-ask-rh850u2c) (`y_ask_rh850u2c`)
- Ethernet T1S interface connected to **ETNF0** peripheral

### Required Connections — ETNF0 Pin Mapping

Only the pins wired on the board are configured:

| Signal | Port Pin | Alternate Function | Description |
|--------|----------|--------------------|-------------|
| ETS0_TX | PORT_20 pin 4 | ALT_OUT3 | Transmit data |
| ETS0_RX_MDC | PORT_20 pin 3 | ALT_OUT3 | Receive data / MDC (direct control) |
| ETS0_ED_MDIO | PORT_20 pin 13 | ALT_OUT4 | Energy detect / MDIO (direct control) |

**Note:** Pins with `renesas,direct-control` property set require direct control register configuration.

### Bus Termination

The bus termination is switched by P17_12:

| Signal | Port Pin | Level |
|--------|----------|-------|
| Bus termination (`ets0_term`) | P17_12 | High: terminated (default), Low: not terminated |

The board devicetree drives P17_12 high at boot with a GPIO hog, as the board is normally at one end of the bus. When the board is not at an end of the bus, drive it low in an application overlay:

```dts
&ets0_term {
	/delete-property/ output-high;
	output-low;
};
```

### Board Connection

Connect the board's 10BASE-T1S port to the 10BASE-T1S network.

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

- [RH850/U2C Starter Kit](https://www.renesas.com/en/design-resources/boards-kits/y-ask-rh850u2c) (`y_ask_rh850u2c`)
- On-board LAN8700 PHY (10/100 Mbps), connected over MII to **ETND0**

### Required Connections — ETND0 Pin Mapping

| Signal | Port Pin | Alternate Function | Direction |
|--------|----------|--------------------|-----------|
| ETH0_MII_TXD0 | PORT_21 pin 2 | ALT_OUT6 | Output |
| ETH0_MII_TXD1 | PORT_21 pin 3 | ALT_OUT4 | Output |
| ETH0_MII_TXD2 | PORT_20 pin 9 | ALT_OUT7 | Output |
| ETH0_MII_TXD3 | PORT_20 pin 10 | ALT_OUT7 | Output |
| ETH0_MII_TX_EN | PORT_20 pin 5 | ALT_OUT4 | Output |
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
| PHY reset (active low) | P17_13 |

### ETH0_RXD0 Routing (P08_2)

`etnd.overlay` drives P08_2 low with a GPIO hog, so that P20_0 is routed to ETH0_RXD0 of the 100BASE-TX interface instead of PMOD1 (SSIFACK). PMOD1 cannot use this pin while ETND0 is selected.

### Board Connection

Connect the board's 100BASE-TX Ethernet port to the network with an Ethernet cable.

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

**Board devicetree** (`y_ask_rh850u2c_r7f702600afabb-c.dts`):

```dts
&ioport17 {
	status = "okay";

	/*
	 * Change to output-low in an application overlay when the board is
	 * not at an end of the bus.
	 */
	ets0_term: ets0_term {
		gpio-hog;
		gpios = <12 GPIO_ACTIVE_HIGH>;
		output-high;
	};
};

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
		reset-gpios = <&ioport17 13 GPIO_ACTIVE_LOW>;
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

**Board overlay to select ETND0** (`boards/renesas/y_ask_rh850u2c/dts/etnd.overlay`):

```dts
&ioport8 {
	status = "okay";

	/* P08_2 low routes P20_0 to ETH0_RXD0 instead of SSIFACK */
	eth0_rxd0_sel {
		gpio-hog;
		gpios = <2 GPIO_ACTIVE_HIGH>;
		output-low;
	};
};

&etnf0 {
	status = "disabled";
};

&ct25205 {
	status = "disabled";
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

- `samples/net/zperf/boards/y_ask_rh850u2c_r7f702600afabb-c.{conf,overlay}`
- `samples/net/zperf/boards/y_ask_rh850u2c_r7f702606afabb-c.{conf,overlay}`

**Build commands:**

```bash
# ETNF0 (10BASE-T1S)
west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/net/zperf

# ETND0
west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/net/zperf -- -DEXTRA_DTC_OVERLAY_FILE="etnd.overlay"
```

**Board config (`y_ask_rh850u2c_r7f702600afabb-c.conf`):**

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

**Board overlay (`y_ask_rh850u2c_r7f702600afabb-c.overlay`):**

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
uart:~$ zperf tcp upload 192.168.10.1 5001 10 1K
Remote port is 5001
Connecting to 192.168.10.1
Duration:     10.00 s
Packet size:  1000 bytes
Rate:         10 Kbps
Starting...
-
Upload completed!
Duration:     10.00 s
Num packets:  11078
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
 Duration:    13.11 s
 rate:        613 Kbps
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
Duration:          10.00 s   (10.00 s)
Num packets:       10845     (10845)
Num packets out order: 0
Num packets lost:  0
Jitter:            418 us
Rate:              9.22 Mbps    (9.23 Mbps)
```

**UDP Download — `zperf udp download <port> [<bind_ip>]`:**

```
uart:~$ zperf udp download 5001
UDP server started on port 5001
[00:08:04.117,000] <inf> net_zperf: Binding to 0.0.0.0
[00:08:04.117,000] <inf> net_zperf: Listening on port 5001
New session started.
End of session!
 duration:           10.09 s
 received packets:   8181
 nb packets lost:    325
 nb packets outorder: 0
 jitter:             276 us
 rate:               9.53 Mbps
```

Push data from the Pi 5 side to the board's UDP download session:

```bash
# Pi 5
iperf -c 192.168.10.11 -u -b 10m -p 5001 -l 1472 -t 10 -i 1 -e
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
Num packets:  4653
Num errors:   0 (retry or fail)
Rate:         32.60 Mbps
```

**TCP Download — `zperf tcp download <port> [<bind_ip>]`:**

```
uart:~$ zperf tcp download 5001
New TCP session started.
TCP session ended
 Duration:    10.04 s
 rate:        44.27 Mbps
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
Num packets:       54395     (54395)
Num packets out order: 0
Num packets lost:  0
Jitter:            232 us
Rate:              46.30 Mbps    (46.30 Mbps)
```

**UDP Download — `zperf udp download <port> [<bind_ip>]`:**

```
uart:~$ zperf udp download 5001
New session started.
End of session!
 duration:           10.01 s
 received packets:   81348
 nb packets lost:    0
 nb packets outorder: 0
 jitter:             455 us
 rate:               95.69 Mbps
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

- `samples/net/dhcpv4_client/boards/y_ask_rh850u2c_r7f702600afabb-c.{conf,overlay}`
- `samples/net/dhcpv4_client/boards/y_ask_rh850u2c_r7f702606afabb-c.{conf,overlay}`

**Build commands:**

```bash
# ETNF0 (10BASE-T1S)
west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/net/dhcpv4_client

# ETND0
west build -p always -b y_ask_rh850u2c/r7f702600afabb-c samples/net/dhcpv4_client -- -DEXTRA_DTC_OVERLAY_FILE="etnd.overlay"
```

**Board config (`y_ask_rh850u2c_r7f702600afabb-c.conf`):**

```kconfig
CONFIG_NET_L2_ETHERNET=y
# Workaround: the sample crashes with the default CONFIG_SIZE_OPTIMIZATIONS
CONFIG_SPEED_OPTIMIZATIONS=y
# The POSIX API does not build with the IAR RH850 C library
CONFIG_POSIX_API=n
```

**Board overlay (`y_ask_rh850u2c_r7f702600afabb-c.overlay`):**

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
[00:00:00.532,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:00.545,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:00.545,000] <inf> net_dhcpv4: Received: 192.168.10.11
[00:00:00.545,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.10.11
[00:00:00.545,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:00.545,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.10.1
[00:00:00.545,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

### Expected Output — ETND0 (100BASE-TX)

```
[00:00:00.011,000] <inf> phy_mii: PHY (31) ID 0
[00:00:00.011,000] <inf> eth_renesas_etnd: ETND 10/100 TSN driver initialized
[00:00:00.011,000] <inf> eth_renesas_etnd: Link DOWN
[00:00:00.011,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.011,000] <inf> net_dhcpv4_client_sample: Start on ethernet@ff940000: index=1
[00:00:01.519,000] <inf> phy_mii: PHY (31) Link speed 100 Mb, full duplex
[00:00:01.519,000] <inf> eth_renesas_etnd: Link UP
[00:00:07.301,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:07.311,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:07.311,000] <inf> net_dhcpv4: Received: 192.168.10.15
[00:00:07.311,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.10.15
[00:00:07.311,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:07.311,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.10.1
[00:00:07.311,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

> **Note:** The warning `DHCP server provided more DNS servers than can be saved` depends on the DHCP server configuration and does not affect the sample.
