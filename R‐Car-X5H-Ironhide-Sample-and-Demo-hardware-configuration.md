Followings are hardware connection and test samples for the R-Car X5H Ironhide board.

## Default UART connection

| Physical Interface        | Location    | Software Interface       | Converter | Further Information|
| --------- | ----------------- | ---------------------------------- |-----------|--------------------|
| CN44_USB_PORT (USB 2.0 Micro-B) | CPU Board             | SCIF1/HSCIF0           | FT2232H-56Q  | Default Zephyr serial on SCIF1/ Linux serial on HSCIF0|

The default UART port can be accessed by connecting a USB 2.0 Micro-B cable to the **CN44_USB_PORT** on the board.

Open a serial terminal, such as Tera Term or minicom, with the following settings:

- Speed: 115200
- Data: 8 bits
- Parity: None
- Stop bits: 1

## Build and Flash Guideline

For required tool and environment setup to develop Zephyr, please check: [System Requirements](https://github.com/renesas/zephyr/wiki/Renesas-R-Car-Gen5-Zephyr-Support#system-requirements)

## 1. Build Command

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 <application_path>
```

## 2. Flash Command

At this time, no direct flashing method is officially supported by this Zephyr port. However, it is possible to load the Zephyr binary via specific method.

## 3. Other CR52 Cores Build and Flash Guideline

By default, the build configuration targets Cortex-R52 Cluster 0 Core 0.
The remaining Cortex-R52 cores run independent images.

To build an image for a different core, apply the appropriate devicetree overlay
to select that core's load address and SCMI shared memory region.

| Core | Load area | SCMI shared memory | MFIS SCP channel |
| --- | --- | --- | --- |
| Cluster 0, core 0 | `sram0` | `scmi_shmem0` | 0 |
| Cluster 0, core 1 | `sram1` | `scmi_shmem1` | 1 |
| Cluster 1, core 0 | `dram0` | `scmi_shmem2` | 4 |

**Example overlay for Cluster 0 Core 1:**

```devicetree
/ {
	chosen {
		zephyr,sram = &sram1;
	};

	firmware {
		scmi {
			shmem = <&scmi_shmem1>;
			mboxes = <&mfis_scp 1>;
		};
	};
};
```

**Build command:**

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 <application_path> \
  -- -DEXTRA_DTC_OVERLAY_FILE=<your_file.overlay>
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).



## UART Sample

* [hello_world](https://docs.zephyrproject.org/latest/samples/hello_world/README.html)

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `$ west build -b rcar_ironhide_x5h/r8a78000/r52 -p always samples/hello_world`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/drivers/uart/echo_bot`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest uart_basic_api (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/uart/uart_basic_api`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

## GPIO Sample

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/basic/blinky`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* [Button](https://docs.zephyrproject.org/latest/samples/basic/button/README.html) (samples/basic/button): Simple button test
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/basic/button`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

## DMA Sample

* zTest chan_blen_transfer (tests/drivers/dma/chan_blen_transfer):
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/dma/chan_blen_transfer`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

## SCMI Protocols Sample

* zTest SCMI Clock Control (tests/drivers/firmware/scmi/renesas/rcar/clock):
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/firmware/scmi/renesas/rcar/clock`
    * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest SCMI Reset Domain (tests/drivers/firmware/scmi/renesas/rcar/reset):
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/firmware/scmi/renesas/rcar/reset`
    * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest SCMI System Power and Power Domain (tests/drivers/firmware/scmi/renesas/rcar/power_system):
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/firmware/scmi/renesas/rcar/power_system`
    * Flash command: refer to [2. Flash Command](#2-flash-command).

## Ethernet Sample

### Hardware Configuration

#### Board

- Renesas **R-Car Ironhide X5H** (rcar_ironhide_x5h_r8a78000_r52)
- Ethernet interface used: **TSN Endpoint Station channel 4** (`tsnes4`), forwarded through **R-Switch3** (`rswitch3`) to one of two external PHYs:

| PHY | R-Switch3 port | XPCS channel | MAC ↔ PHY interface | Line side | MDIO bus / address | Default in sample overlay |
|-----|----------------|--------------|---------------------|-----------|--------------------|---------------------------|
| **TI DP83869** (`phy2`) | Port 5 (`port5`) | `pcs_ch5` | SGMII | 1000BASE-T (copper, RJ45) | `mdio4` / 2 | Yes |
| **Renesas Q32xx** (`phy1`) | Port 4 (`port4`) | `pcs_ch4` | USXGMII (10G) | 2500BASE-T1 (automotive single pair) | `mdio4` / 1 | No — needs the [Q32xx overlay](#selecting-the-q32xx-phy) |

Only one PHY path is enabled at a time.

#### Ethernet Data Path

DP83869 (default):

```
TSNES4 (R-Switch3 port 9)
  -> R-Switch3 (rswitch3) Port 5 (port5, port@5)
  -> XPCS channel 5 (pcs_ch5, SGMII)
  -> Multi-Protocol PHY (mp_phy)
  -> TI DP83869 PHY (phy2, on mdio4, address 2)  -> 1000BASE-T
```

Q32xx:

```
TSNES4 (R-Switch3 port 9)
  -> R-Switch3 (rswitch3) Port 4 (port4, port@4)
  -> XPCS channel 4 (pcs_ch4, USXGMII)
  -> Multi-Protocol PHY (mp_phy)
  -> Renesas Q32xx PHY (phy1, on mdio4, address 1)  -> 2500BASE-T1
```

#### Required Connections

| PHY | Connection to link partner |
|-----|----------------------------|
| DP83869 | Standard RJ45 Ethernet cable to the host PC (or a switch). The link comes up at 1 Gbps. |
| Q32xx | 2500BASE-T1 automotive Ethernet cable to a 2500BASE-T1 link partner, for example a T1 ↔ BASE-T media converter connected to the host PC. The board PHY is configured as **master**, so the link partner must be **slave**. The link comes up at 2.5 Gbps. |

![Ethernet hardware connection](images/gen5/ethernet_hw_connection.svg)

- **Setup A (DP83869):** connect the host PC NIC directly to the board RJ45 port.
- **Setup B (Q32xx):** connect the host PC NIC to the BASE-T (RJ45) side of the media converter, and the 2500BASE-T1 side of the converter to the board T1 port. The host–converter link runs at 2.5 Gbps only if both the host NIC and the converter support 2.5GBASE-T. Otherwise it runs at 1 Gbps and limits the throughput to 1 Gbps.
- In both setups, connect a USB 2.0 Micro-B cable from the host PC to **CN44** for the Zephyr console/shell (see [Default UART connection](#default-uart-connection)).

Both PHYs are managed over the same MDIO bus (`mdio4`):

| Signal | Pin | Function | Description |
|--------|-----|----------|--------------|
| RSW3 ETHA4 MDC  | PIN_ETH25G0_MDC  | FUNC_ETH25G2_MDC  | MDIO clock for the `mdio4` PHY management bus |
| RSW3 ETHA4 MDIO | PIN_ETH25G0_MDIO | FUNC_ETH25G2_MDIO | MDIO data for the `mdio4` PHY management bus |

> The SGMII/USXGMII data lanes between the SoC (XPCS channel 4/5, through the internal Multi-Protocol PHY `mp_phy`) and the PHYs are routed on the board. They need no external jumper configuration.

#### Pin Control DTS

Defined in `rcar_ironhide_x5h_r8a78000_r52-pinctrl.dtsi`:

```dts
rsw3_etha4_mdc_default: rsw3_etha4_mdc_default {
    pin = <PIN_ETH25G0_MDC FUNC_ETH25G2_MDC>;
};

rsw3_etha4_mdio_default: rsw3_etha4_mdio_default {
    pin = <PIN_ETH25G0_MDIO FUNC_ETH25G2_MDIO>;
};

tsnes4_match_default: tsnes4_match_default {
    pin = <PIN_ETHES4_MATCH FUNC_ETHES4_MATCH>;
};

tsnes4_pps_default: tsnes4_pps_default {
    pin = <PIN_ETHES4_PPS FUNC_ETHES4_PPS>;
};

tsnes4_capture_default: tsnes4_capture_default {
    pin = <PIN_ETHES4_CAPTURE FUNC_ETHES4_CAPTURE>;
};
```

#### PHY Configuration

| Parameter | TI DP83869 | Renesas Q32xx |
|-----------|------------|---------------|
| DT compatible | `ti,dp83869` | `renesas,q32xx-phy` |
| PHY address (on `mdio4`) | 2 | 1 |
| MAC-side interface | SGMII (`DP83869_OP_MODE_SGMII_COPPER_ETHERNET`) | USXGMII (`renesas,serdes-speed = "10G_USXGMII"`) |
| Line rate | 1000BASE-T | 2500BASE-T1 (`renesas,line-rate`) |
| Role | Auto-negotiation | Master (`renesas,master-slave = "master"`) |
| Driver | `CONFIG_PHY_TI_DP83869` | `CONFIG_PHY_RENESAS_Q32XX` |

MAC address of `tsnes4`: `74:90:50:48:DF:57`. It is fixed by `local-mac-address` in the board DTS and is the same for both PHY paths.

#### Driver Kconfig Parameters

| Config Symbol | Default | Range | Description |
|---------------|---------|-------|--------------|
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES` | y (auto) | — | Enable the Renesas TSN Endpoint Station (TSN-ES) Ethernet controller |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_BUFFER_POOL_SIZE` | 3145728 | 65536–4194304 | Total DMA buffer pool size (bytes) |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_MAX_FRAME_SIZE` | 1522 | 64–9000 | Maximum Ethernet frame size (bytes) |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_RX_THREAD_PRIORITY` | 2 | — | RX descriptor processing thread priority |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_RX_THREAD_STACK` | 2048 | 1024–8192 | RX descriptor processing thread stack size (bytes) |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_DESCRIPTOR_CACHE_ALIGN` | 64 | — | Descriptor cache line alignment (bytes) |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_ENABLE_DMA_CACHE_OPS` | n | — | Explicit cache flush/invalidate for DMA buffers. **Must be `y` on the Cortex-R52 with D-cache enabled**; the zperf and dhcpv4_client board configs set it. |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_CONFIG_LOOPBACK` | n | — | Configuration loopback mode for testing |
| `CONFIG_ETH_RENESAS_RCARSOC_RSWITCH3` | y (auto) | — | Enable the Renesas R-Switch 3 driver (switch fabric that TSN-ES attaches to). Selects `CONFIG_PHY_RENESAS_PCS`. |
| `CONFIG_ETH_RENESAS_RSWITCH3_TIMEOUT` | 100000 | — | Register access timeout (us) |
| `CONFIG_ETH_RENESAS_RSWITCH3_INIT_PRIORITY` | 55 | — | R-Switch3 init priority (after MDIO/PHY, before `CONFIG_ETH_INIT_PRIORITY`) |
| `CONFIG_PHY_RENESAS_PCS` | y (selected) | — | Renesas Ethernet PCS (XPCS) channel driver |
| `CONFIG_PHY_RENESAS_PCS_TIMEOUT_US` | 100000 | — | PCS register access timeout during SerDes bring-up (us) |
| `CONFIG_PHY_TI_DP83869` | y (auto) | — | TI DP83869 PHY driver (enabled when `phy2` is `okay`) |
| `CONFIG_PHY_RENESAS_Q32XX` | y (auto) | — | Renesas Q32xx PHY driver (enabled when `phy1` is `okay`) |

#### DTS Node Reference

SoC-level nodes in `rcar_gen5_cr52.dtsi` / `r8a78000.dtsi`. The parent nodes `eth_pcs` and `rswitch3` are `okay`. The PCS channels, R-Switch3 ports and `tsnes4` are **disabled by default**:

```dts
eth_pcs: pcs@c9c50000 {
    compatible = "renesas,r8a78000-ether-pcs";
    status = "okay";

    pcs_ch4: phy@4 {
        compatible = "renesas,rcar-ether-pcs-channel";
        reg = <4>;
        phys = <&mp_phy 2 0>;
        phy-mode = "usxgmii";
        status = "disabled";
    };

    pcs_ch5: phy@5 {
        compatible = "renesas,rcar-ether-pcs-channel";
        reg = <5>;
        phys = <&mp_phy 2 1>;
        phy-mode = "sgmii";
        status = "disabled";
    };
};

rswitch3: ethernet@c9bc0000 {
    compatible = "renesas,rcarsoc-rswitch3";
    status = "okay";

    port4: port@4 {
        compatible = "renesas,rcarsoc-rswitch3-port";
        reg = <4>;
        xpcs = <&pcs_ch4>;
        status = "disabled";
    };

    port5: port@5 {
        compatible = "renesas,rcarsoc-rswitch3-port";
        reg = <5>;
        xpcs = <&pcs_ch5>;
        status = "disabled";
    };
};

/* TSN Endpoint Station channel 4 */
tsnes4: ethernet@c9c70000 {
    compatible = "renesas,rcarsoc-eth-tsnes";
    channel = <4>;
    renesas,rswitch = <&rswitch3>;
    renesas,rswitch-if = <9>;
    renesas,rswitch-forward-ports = <BIT(5)>;   /* default: port5 / DP83869 */
    status = "disabled";
};
```

Board-level settings in `rcar_ironhide_x5h_r8a78000_r52.dts` (MDIO bus, PHYs, port-to-PHY binding and MAC address):

```dts
&mdio4 {
    pinctrl-0 = <&rsw3_etha4_mdc_default &rsw3_etha4_mdio_default>;
    pinctrl-names = "default";
    status = "disabled";

    phy1: ethernet-phy@1 {
        compatible = "renesas,q32xx-phy";
        reg = <1>;
        renesas,master-slave = "master";
        renesas,line-rate = "2500BASE-T1";
        renesas,serdes-speed = "10G_USXGMII";
        status = "disabled";
    };

    phy2: ethernet-phy@2 {
        compatible = "ti,dp83869";
        reg = <2>;
        ti,op-mode = <DP83869_OP_MODE_SGMII_COPPER_ETHERNET>;
        status = "disabled";
    };
};

&port4 {
    phy-mode = "usxgmii";
    phy-handle = <&phy1>;
};

&port5 {
    phy-mode = "sgmii";
    phy-handle = <&phy2>;
};

&tsnes4 {
    pinctrl-0 = <&tsnes4_match_default
        &tsnes4_pps_default
        &tsnes4_capture_default>;
    pinctrl-names = "default";
    local-mac-address = [74 90 50 48 df 57];
    status = "disabled";
};
```

> The Ethernet nodes stay `disabled` at board level because not every application needs Ethernet. Each sample enables them in a board devicetree overlay. The overlay enables one PHY path: `tsnes4` + `pcs_chX` + `portX` + `mdio4` + the PHY.
>
> `renesas,rswitch-forward-ports` on `tsnes4` must match the enabled R-Switch3 port: `BIT(5)` for DP83869 (port5), `BIT(4)` for Q32xx (port4). You can check the value in the boot log line `Configured forwarding between TSN-ES4 (port 9) and external ports mask 0x20` (DP83869) or `mask 0x10` (Q32xx).

#### Selecting the PHY

##### DP83869 (default)

The overlay in `samples/net/zperf/boards/` and `samples/net/dhcpv4_client/boards/` (`rcar_ironhide_x5h_r8a78000_r52.overlay`) already enables the DP83869 path:

```dts
&tsnes4 {
    status = "okay";
};

&pcs_ch5 {
    status = "okay";
};

&port5 {
    status = "okay";
};

&mdio4 {
    status = "okay";
};

&phy2 {
    status = "okay";
};
```

##### Selecting the Q32xx PHY

Create an overlay file, for example `q32xx.overlay`, with the following content:

```dts
&tsnes4 {
    renesas,rswitch-forward-ports = <BIT(4)>;
    status = "okay";
};

&pcs_ch4 {
    status = "okay";
};

&port4 {
    status = "okay";
};

&mdio4 {
    status = "okay";
};

&phy1 {
    status = "okay";
};
```

Pass it with `-DDTC_OVERLAY_FILE`. When `DTC_OVERLAY_FILE` is given, Zephyr does **not** apply the sample's `boards/*.overlay`, so the DP83869 path stays disabled:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 <sample_path> -- -DDTC_OVERLAY_FILE=<path>/q32xx.overlay
```

The board `.conf` file in `boards/` is still applied.

---

### Software Setup (Host PC)

The host PC that is connected to the board needs the following software to run the Ethernet tests and to read the serial log (Ubuntu/Debian commands shown). Building the samples is not covered here, and it can be done on a different machine. See [Build and Flash Guideline](#build-and-flash-guideline).

| Software | Purpose | Needed by | Install |
|----------|---------|-----------|---------|
| Serial terminal (`minicom`, `picocom` or Tera Term) | Zephyr console and shell on CN44 (115200 8N1) | All | `sudo apt install minicom` |
| **iperf2** (`iperf` v2.0.10 or newer) | Throughput peer for zperf. **Do not use iperf3.** | zperf | `sudo apt install iperf` |
| DHCPv4 server (`dnsmasq`, or ISC `dhcpd`/`kea`) | Gives the board its IPv4 address | dhcpv4_client, zperf with DHCP | `sudo apt install dnsmasq` |
| `iproute2` (`ip`) | Set the host NIC IP address, read interface counters | All | Installed by default |
| Wireshark / `tshark` | Capture frames on the host NIC | Optional | `sudo apt install wireshark` |

Check the tools:

```sh
iperf -v          # must show "iperf version 2.x"
dnsmasq --version
```

#### Host network setup

1. Give the host NIC connected to the board (or to the media converter) a static IP address. The router address in the test logs is the host itself: `192.168.28.1` in the DP83869 test and `192.168.12.1` in the Q32xx test.

   ```sh
   sudo ip addr add 192.168.28.1/24 dev <iface>
   sudo ip link set <iface> up
   ```

2. Configure `dnsmasq` to serve DHCP only on that NIC. Create `/etc/dnsmasq.d/zephyr-eth.conf`:

   ```
   interface=<iface>
   bind-interfaces
   dhcp-range=192.168.28.20,192.168.28.100,255.255.255.0,12h
   dhcp-option=option:router,192.168.28.1
   ```

   Then restart it and watch the leases:

   ```sh
   sudo systemctl restart dnsmasq
   journalctl -u dnsmasq -f      # shows DHCPDISCOVER / DHCPOFFER / DHCPACK for 74:90:50:48:df:57
   ```

   > If `dnsmasq` fails to start because port 53 is already used (for example by `systemd-resolved`), add `port=0` to the file. This disables the DNS function and keeps DHCP.

3. If a firewall is active, allow the DHCP and iperf ports:

   ```sh
   sudo ufw allow 67/udp
   sudo ufw allow 5001
   ```

For a static IP setup (no DHCP), only step 1 is needed. Use an address in the same subnet as `CONFIG_NET_CONFIG_MY_IPV4_ADDR` (for example `10.239.136.1/24` for the default `10.239.136.215`).

---

### Sample Application — `samples/net/zperf`

The [zperf](https://docs.zephyrproject.org/latest/samples/net/zperf/README.html) sample is a network benchmark tool. It measures TCP and UDP upload and download throughput against `iperf` on a host PC.

**Requirements**:

- Host PC with **iperf2** (not iperf3) and a serial terminal. See [Software Setup (Host PC)](#software-setup-host-pc).
- A DHCPv4 server on the host PC if the board gets its IP address through DHCP. See [Host network setup](#host-network-setup) and [IP address configuration](#ip-address-configuration).
- Wireshark on the host PC (optional)

**Board-specific files:**

- `samples/net/zperf/boards/rcar_ironhide_x5h_r8a78000_r52.conf`
- `samples/net/zperf/boards/rcar_ironhide_x5h_r8a78000_r52.overlay`

**Build command (DP83869):**

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf
```

**Build command (Q32xx):**

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -- -DDTC_OVERLAY_FILE=<path>/q32xx.overlay
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).

**Board overlay:** see [Selecting the PHY](#selecting-the-phy).

**Board config (`rcar_ironhide_x5h_r8a78000_r52.conf`):**

```kconfig
CONFIG_NET_L2_ETHERNET=y
CONFIG_NET_STATISTICS=y
CONFIG_NET_CONFIG_MY_IPV4_ADDR="10.239.136.215"
CONFIG_NET_CONFIG_PEER_IPV4_ADDR="10.239.136.1"

CONFIG_NET_PKT_RX_COUNT=512
CONFIG_NET_PKT_TX_COUNT=512
CONFIG_NET_BUF_RX_COUNT=512
CONFIG_NET_BUF_TX_COUNT=512
CONFIG_NET_BUF_DATA_SIZE=1024

CONFIG_NET_TX_STACK_SIZE=8192
CONFIG_NET_RX_STACK_SIZE=8192
CONFIG_NET_TCP_WORKQ_STACK_SIZE=8192
CONFIG_NET_MGMT_EVENT_STACK_SIZE=8192
CONFIG_NET_SOCKETS_SERVICE=y
CONFIG_NET_SOCKETS_SERVICE_STACK_SIZE=8192
CONFIG_ETH_RENESAS_RCARSOC_TSNES_ENABLE_DMA_CACHE_OPS=y
```

#### IP address configuration

By default, the board uses the **static** address `CONFIG_NET_CONFIG_MY_IPV4_ADDR` (`10.239.136.215`). To use static addressing, change `CONFIG_NET_CONFIG_MY_IPV4_ADDR` / `CONFIG_NET_CONFIG_PEER_IPV4_ADDR` to match your bench, and give the host PC an address in the same subnet.

To get the address from a DHCPv4 server instead (as in the example logs below), create an extra config file, for example `dhcp.conf`:

```kconfig
CONFIG_NET_DHCPV4=y
CONFIG_NET_CONFIG_MY_IPV4_ADDR=""
CONFIG_NET_CONFIG_PEER_IPV4_ADDR=""
```

and add it to the build:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -- -DEXTRA_CONF_FILE=<path>/dhcp.conf
# Q32xx + DHCP
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -- -DDTC_OVERLAY_FILE=<path>/q32xx.overlay -DEXTRA_CONF_FILE=<path>/dhcp.conf
```

#### Expected Boot Output

DP83869 (link up at 1 Gbps, `speed: 32` = `LINK_FULL_1000BASE`, forwarding mask `0x20` = port 5):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.118,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.152,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.156,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.158,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.158,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.162,000] <inf> eth_tsnes: RAM init successful
[00:00:00.162,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.162,000] <inf> eth_tsnes: TSNES hardware modules initialized
[00:00:00.162,000] <inf> eth_rswitch3: attach tsnes device mac address: 74:90:50:48:df:57
*** Booting Zephyr OS build wip_rcarsoc_20260810-81-g970104fe7229 ***
[00:00:00.162,000] <inf> net_config: Initializing network
[00:00:00.162,000] <inf> net_config: Waiting interface 1 (0x10270368) to be up...
[00:00:03.673,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:03.677,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:03.683,000] <inf> eth_rswitch3: Configured forwarding between TSN-ES4 (port 9) and external ports mask 0x20
[00:00:03.683,000] <inf> net_config: Interface 1 (0x10270368) coming up
[00:00:03.683,000] <inf> net_config: Running dhcpv4 client...
[00:00:03.784,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:04.690,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:04.690,000] <inf> net_config: IPv4 address: 192.168.28.29
[00:00:04.690,000] <inf> net_config: Lease time: 43200 seconds
[00:00:04.690,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:04.690,000] <inf> net_config: Router: 192.168.28.1
uart:~$
```

Q32xx (link up at 2.5 Gbps, `speed: 64` = `LINK_FULL_2500BASE`, forwarding mask `0x10` = port 4):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.364,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.368,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.376,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.376,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.380,000] <inf> eth_tsnes: RAM init successful
[00:00:00.380,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.380,000] <inf> eth_tsnes: TSNES hardware modules initialized
[00:00:00.380,000] <inf> eth_rswitch3: attach tsnes device mac address: 74:90:50:48:df:57
*** Booting Zephyr OS build wip_rcarsoc_20260810-81-g970104fe7229 ***
[00:00:00.380,000] <inf> net_config: Initializing network
[00:00:00.380,000] <inf> net_config: Waiting interface 1 (0x1026fd08) to be up...
[00:00:01.402,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.404,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.407,000] <inf> eth_rswitch3: Configured forwarding between TSN-ES4 (port 9) and external ports mask 0x10
[00:00:01.407,000] <inf> net_config: Interface 1 (0x1026fd08) coming up
[00:00:01.407,000] <inf> net_config: Running dhcpv4 client...
[00:00:01.508,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:05.414,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:05.414,000] <inf> net_config: IPv4 address: 192.168.12.29
[00:00:05.414,000] <inf> net_config: Lease time: 43200 seconds
[00:00:05.414,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:05.414,000] <inf> net_config: Router: 192.168.12.1
uart:~$
```

With the static IP configuration, the `Running dhcpv4 client...` / `net_dhcpv4` lines are replaced by `net_config: IPv4 address: 10.239.136.215`.

#### Test Procedure

The examples below use these addresses. Replace them with the addresses on your own bench (run `net iface` in the Zephyr shell to check the board address):

| Item | DP83869 test | Q32xx test |
|------|--------------|------------|
| Host PC (`<host_ip>`) | `192.168.28.1` | `192.168.12.1` |
| Board (`<board_ip>`) | `192.168.28.29` | `192.168.12.29` |
| Port | `5001` | `5001` |

**1. Check the connection first:**

```sh
# Host PC
ping <board_ip>
```

```
# Zephyr shell
net iface
net ping <host_ip>
```

**2. Parameter notes:**

- **Always start the server side first**, then the client.
- `zperf ... 1K` means a packet size of **1000 bytes**; `iperf -l 1K` means **1024 bytes**. The difference is small, but keep it in mind when you compare results.
- `iperf -B <ip>` binds the iperf server to the given host IP.
- For UDP, the rate given to the client (`1000M` = 1 Gbps) is the **offered** rate, not the achieved rate.

**3. TCP Upload (board → host):**

Host PC (server, start first):

```sh
iperf -s -l 1K -B <host_ip> -p 5001
```

Zephyr (client). Syntax: `zperf tcp upload <host_ip> <port> <duration_s> <packet_size>`

```
uart:~$ zperf tcp upload 192.168.28.1 5001 10 1K
Remote port is 5001
Connecting to 192.168.28.1
Duration:       10.00 s
Packet size:    1000 bytes
Rate:           10 Kbps
Starting...
-
Upload completed!
Duration:               10.00 s
Num packets:            271935
Num errors:             0 (retry or fail)
Rate:                   217.54 Mbps
```

Host side:

```
[  1] local 192.168.28.1 port 5001 connected with 192.168.28.29 port 45774
[ ID] Interval       Transfer     Bandwidth
[  1] 0.0000-10.0023 sec   259 MBytes   217 Mbits/sec
```

**4. TCP Download (host → board):**

Zephyr (server, start first). Syntax: `zperf tcp download <port> <board_ip>`

```
uart:~$ zperf tcp download 5001 192.168.28.29
TCP server started on port 5001
<inf> net_zperf: Binding to 192.168.28.29
<inf> net_zperf: Listening on port 5001
New TCP session started.
TCP session ended
 Duration:              10.01 s
 rate:                  386.98 Mbps
```

Host PC (client):

```
$ iperf -l 1K -c 192.168.28.29 -p 5001
[  1] local 192.168.28.1 port 57720 connected with 192.168.28.29 port 5001
[ ID] Interval       Transfer     Bandwidth
[  1] 0.0000-10.0116 sec   462 MBytes   387 Mbits/sec
```

The zperf TCP server keeps running after a session ends. A second `zperf tcp download` prints `TCP server already started!`, and the host can run the client again.

**5. UDP Upload (board → host):**

Host PC (server, start first):

```sh
iperf -u -s -l 1K -B <host_ip> -p 5001
```

Zephyr (client). Syntax: `zperf udp upload <host_ip> <port> <duration_s> <packet_size> <rate>`

```
uart:~$ zperf udp upload 192.168.28.1 5001 10 1K 1000M
...
Upload completed!
Statistics:             server  (client)
Duration:               9.99 s  (10.00 s)
Num packets:            450175  (450175)
Num packets out order:  0
Num packets lost:       711
Jitter:                 84 us
Rate:                   359.57 Mbps     (360.14 Mbps)
```

Host side:

```
[ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
[  1] 0.0000-9.9998 sec   429 MBytes   360 Mbits/sec   0.084 ms 711/450175 (0.16%)
```

**6. UDP Download (host → board):**

Zephyr (server, start first):

```
uart:~$ zperf udp download 5001 192.168.28.29
UDP server started on port 5001
New session started.
End of session!
 duration:              10.02 s
 received packets:      668049
 nb packets lost:       478352
 nb packets outorder:   0
 jitter:                        16 us
 rate:                  545.95 Mbps
```

Host PC (client):

```
$ iperf -u -l 1K -c 192.168.28.29 -p 5001 -b 1000M
[  1] 0.0000-10.0001 sec  1.09 GBytes   939 Mbits/sec
[  1] Sent 1146450 datagrams
[  1] Server Report:
[ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
[  1] 0.0000-10.0240 sec   652 MBytes   546 Mbits/sec   0.016 ms 478352/668049 (72%)
```

The Zephyr shell prints loss, jitter and rate at `End of session!`. The host prints them in the `Server Report` line.


---

### Sample Application — `samples/net/dhcpv4_client`

The [dhcpv4_client](https://docs.zephyrproject.org/latest/samples/net/dhcpv4_client/README.html) sample starts a DHCPv4 client and gets an IPv4 address from the DHCPv4 server. It prints the address, lease time, netmask and router to the serial console.

**Requirements**:

- DHCPv4 server (for example `dnsmasq`) on the host PC interface connected to the board. See [Host network setup](#host-network-setup).
- Wireshark on the host PC (optional)

**Board-specific files:**

- `samples/net/dhcpv4_client/boards/rcar_ironhide_x5h_r8a78000_r52.conf`
- `samples/net/dhcpv4_client/boards/rcar_ironhide_x5h_r8a78000_r52.overlay`

**Build command (DP83869):**

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client
```

**Build command (Q32xx):**

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client -- -DDTC_OVERLAY_FILE=<path>/q32xx.overlay
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).

**Board overlay (`rcar_ironhide_x5h_r8a78000_r52.overlay`):** same as the zperf overlay. It enables `tsnes4`, `pcs_ch5`, `port5`, `mdio4` and `phy2` (DP83869). For Q32xx, see [Selecting the Q32xx PHY](#selecting-the-q32xx-phy).

**Board config (`rcar_ironhide_x5h_r8a78000_r52.conf`):**

```kconfig
CONFIG_NET_L2_ETHERNET=y
CONFIG_ETH_RENESAS_RCARSOC_TSNES_ENABLE_DMA_CACHE_OPS=y
```

#### Expected Output

DP83869:

```
*** Booting Zephyr OS build wip_rcarsoc_20260810-81-g970104fe7229 ***
[00:00:00.189,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.189,000] <inf> net_dhcpv4_client_sample: Start on ethernet@c9c70000: index=1
[00:00:03.673,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:03.677,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:03.683,000] <inf> eth_rswitch3: Configured forwarding between TSN-ES4 (port 9) and external ports mask 0x20
[00:00:09.689,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:09.693,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:09.693,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:09.693,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.28.29
[00:00:09.693,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:09.693,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.28.1
[00:00:09.693,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

Q32xx:

```
*** Booting Zephyr OS build wip_rcarsoc_20260810-81-g970104fe7229 ***
[00:00:00.407,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.407,000] <inf> net_dhcpv4_client_sample: Start on ethernet@c9c70000: index=1
[00:00:01.402,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.404,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.407,000] <inf> eth_rswitch3: Configured forwarding between TSN-ES4 (port 9) and external ports mask 0x10
[00:00:05.409,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:05.414,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:05.414,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:05.414,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.12.29
[00:00:05.414,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:05.414,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.12.1
[00:00:05.414,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

The driver init lines before `*** Booting Zephyr OS ***` are the same as in the [zperf boot output](#expected-boot-output).

> **Note:** The warning `DHCP server provided more DNS servers than can be saved` is harmless. It does not affect DHCPv4.

A Wireshark capture on the host, filtered on `eth.addr == 74:90:50:48:DF:57` (the `tsnes4` MAC address), shows the DHCP Discover/Request frames on the wire, sent from `RenesasE_48:df:57 (74:90:50:48:df:57)`.

![alt text](images/gen5/dhcpv4_client_wireshark.png)


---

## PTP Clock Sample

### Hardware configuration

Refer to the Ethernet sample's [Hardware Configuration](#hardware-configuration) and [Software Setup (Host PC)](#software-setup-host-pc) sections for the required board connections and host-side tools.

### Software setup

Before running the gPTP sample, complete the Ethernet sample host setup in [Software Setup (Host PC)](#software-setup-host-pc), including the serial console and any Ethernet peer requirements.

The [ethernet gptp sample](https://docs.zephyrproject.org/latest/samples/net/ethernet/gptp/README.html#gptp) demonstrates the Zephyr Generic Precision Time Protocol (gPTP) implementation over the Ethernet interface available on the R-Car X5H Ironhide platform.

The application participates in gPTP synchronization and can act as either a Grand Master (GM) or a Slave depending on the network topology and the Best Master Clock Algorithm (BMCA) result.

#### **Requirements**

A gPTP-capable peer device is required on the network for clock synchronization.

The Linux host must run one of the following applications:

- [AVnu gPTP Daemon (Recommended)](https://github.com/Avnu/gptp)
  - Designed specifically for IEEE 802.1AS (gPTP) operation.
  - Recommended when the host network adapter supports hardware PTP timestamping.
  - Provides better interoperability with TSN and AVB environments.
  - Generally results in fewer AS-capability and synchronization issues.
  - See the sample `README.rst` for installation and execution instructions.

- LinuxPTP (`ptp4l`)
  - Can be used as an alternative gPTP peer on a Linux host.
  - Additional configuration is required for IEEE 802.1AS compatibility.
  - Hardware timestamping is strongly recommended; software timestamping may reduce synchronization accuracy.
  - Incorrect configuration may result in the peer being reported as *not AS-capable*, preventing successful synchronization.
  - Clone the repository:

    ```bash
    git clone git://git.code.sf.net/p/linuxptp/code
    ```

  - Build the application by following the instructions in `README.org`.
  - Copy `default.cfg` to a new file such as `zephyr-ptp.cfg`.
  - Read the provided `gPTP.cfg` file and apply the required field/value changes from it to `zephyr-ptp.cfg`.

- Check whether the network interface supports hardware PTP timestamping:

  ```bash
  ethtool -T <iface>
  ```

  where `<iface>` is the Ethernet interface connected to the target board.

  Hardware PTP timestamping support can be confirmed if the output contains capabilities such as:

  ```text
  hardware-transmit
  hardware-receive
  hardware-raw-clock
  ```

  The presence of a non-negative `PTP Hardware Clock` index also indicates that the network adapter provides a hardware PTP clock, for example:

  ```text
  PTP Hardware Clock: 0
  ```

#### **Board-specific files**
These files are expected to be same as zperf sample's files
- `samples/net/ethernet/gptp/boards/rcar_ironhide_x5h_r8a78000_r52.conf`
- `samples/net/ethernet/gptp/boards/rcar_ironhide_x5h_r8a78000_r52.overlay`

#### **Build command**
Build the sample using the R-Switch 3 gPTP timestamp capture functionality:
```bash
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/ethernet/gptp
```
Build the sample using the TSN-ES4 gPTP timestamp capture functionality:
```bash
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/ethernet/gptp -- -DEXTRA_DTC_OVERLAY_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay
```


#### **Flash command:**
Refer to [2. Flash Command](#2-flash-command).

#### **Running the sample**
1. Connect the target board to the Linux host through desired Ethernet port
2. Start the host gPTP application.
3. Flash the Zephyr image to the target board.
4. Open a serial console connected to the target board.

Once the Ethernet link is established, the sample automatically participates in gPTP synchronization and may assume either the Grand Master or Slave role depending on the Best Master Clock Algorithm (BMCA) result.

#### **Expected output**

Zephyr side: After booting
```
uart:~$ net gptp
Port Interface          Role
 1   0x10260f58 [1]     SLAVE

SiteSyncSync state machine variables:
        Current state                  : RECEIVING_SYNC
        A PortSyncSync struct is ready : no
ClockSlaveSync state machine variables:
        Current state                  : SEND_SYNC_IND
        A PortSyncSync struct is ready : no
        The local clock has expired    : no
PortRoleSelection state machine variables:
        Current state                  : ROLE_SELECTION
ClockMasterSyncReceive state machine variables:
        Current state                  : WAITING
        A ClockSourceTime              : yes
        The local clock has expired    : no
uart:~$ net gptp 1
Port id    : 1 (SLAVE)
Interface  : 0x10260f58 [1]
Clock id   : 74:90:50:ff:fe:48:df:57
Version    : 2
AS capable : yes

Configuration:
Time synchronization and Best Master Selection enabled        : yes
The port is measuring the path delay                          : yes
One way propagation time on the link attached to this port    : 1069 ns
Propagation time threshold for the link attached to this port : 100000 ns
Estimate of the ratio of the frequency with the peer          : 0
Asymmetry on the link relative to the grand master time base  : 0
Maximum interval between sync messages                        : 375000000
Maximum number of Path Delay Requests without a response      : 3
Current Sync sequence id for this port                        : 61793
Current Path Delay Request sequence id for this port          : 34562
Current Announce sequence id for this port                    : 8880
Current Signaling sequence id for this port                   : 37898
Whether neighborRateRatio needs to be computed for this port  : yes
Whether neighborPropDelay needs to be computed for this port  : yes
Initial Announce Interval as a Logarithm to base 2            : 0
Current Announce Interval as a Logarithm to base 2            : 0
Initial Sync Interval as a Logarithm to base 2                : -4
Current Sync Interval as a Logarithm to base 2                : -4
Initial Path Delay Request Interval as a Logarithm to base 2  : 0
Current Path Delay Request Interval as a Logarithm to base 2  : 0
Time without receiving announce messages before running BMCA  : 3000 ms (3)
Time without receiving sync messages before running BMCA      : 0 ms (3)
Sync event transmission interval for the port                 : 62 ms
Path Delay Request transmission interval for the port         : 1000 ms
BMCA default priority1                                        : 248
BMCA default priority2                                        : 248

Runtime status:
Current global port state                                : SLAVE
Path Delay Request state machine variables:
        Current state                                    : WAIT_ITV_TIMER
        Initial Path Delay Response Peer Timestamp       : 1791551550976174365
        Initial Path Delay Response Ingress Timestamp    : 95538196012
        Path Delay Response messages received            : 1
        Path Delay Follow Up messages received           : 1
        Number of lost Path Delay Responses              : 0
        Timer expired send a new Path Delay Request      : 0
        NeighborRateRatio has been computed successfully : 1
        Path Delay has already been computed after init  : 0
        Count consecutive reqs with multiple responses   : 0
Path Delay Response state machine variables:
        Current state                                    : INITIAL_WAIT_REQ
SyncReceive state machine variables:
        Current state                                    : WAIT_SYNC
        A Sync Message has been received                 : no
        A Follow Up Message has been received            : no
        A Follow Up Message timeout                      : no
        Time at which a Sync Message without Follow Up
                                     will be discarded   : 0
SyncSend state machine variables:
        Current state                                    : SEND_SYNC
        A MDSyncSend structure has been received         : no
        The timestamp for the sync msg has been received : no
PortSyncSyncReceive state machine variables:
        Current state                                    : RECEIVED_SYNC
        Grand Master / Local Clock frequency ratio       : 0.997368
        A MDSyncReceive struct is ready to be processed  : no
        Expiry of SyncReceiptTimeoutTimer                : no
PortSyncSyncSend state machine variables:
        Current state                                    : SYNC_RECEIPT_TIMEOUT
        Follow Up Correction Field of last recv PSS      : 0
        Upstream Tx Time of the last recv PortSyncSync   : 14624972615
        Rate Ratio of the last received PortSyncSync     : 1.000000
        GM Freq Change of the last received PortSyncSync : 0.000000
        GM Time Base Indicator of last recv PortSyncSync : 0
        Received Port Number of last recv PortSyncSync   : 0
        PortSyncSync structure is ready to be processed  : yes
        Flag when the half_sync_itv_timer has expired    : yes
        Has half_sync_itv_timer expired twice            : no
        Has syncReceiptTimeoutTime expired               : yes
PortAnnounceReceive state machine variables:
        Current state                                    : RECEIVE
        An announce message is ready to be processed     : no
PortAnnounceInformation state machine variables:
        Current state                                    : CURRENT
        Expired announce information                     : no
PortAnnounceTransmit state machine variables:
        Current state                                    : POST_IDLE
        Trigger announce information                     : no

Statistics:
Sync messages received                 : 712
Follow Up messages received            : 785
Path Delay Request messages received   : 92
Path Delay Response messages received  : 92
Path Delay messages threshold exceeded : 1
Path Delay Follow Up messages received : 92
Announce messages received             : 92
ptp messages discarded                 : 0
Sync reception timeout                 : 3
Announce reception timeout             : 0
Path Delay Requests without a response : 4
Sync messages sent                     : 14
Follow Up messages sent                : 14
Path Delay Request messages sent       : 96
Path Delay Response messages sent      : 92
Path Delay Response FUP messages sent  : 92
Announce messages sent                 : 2
```

Host side (AVnu PTP)
```
INFO     : GPTP [20:14:58:188] gPTP starting
INFO     : GPTP [20:14:58:188] priority1 = 248
INFO     : GPTP [20:14:58:188] announceReceiptTimeout: 3
INFO     : GPTP [20:14:58:188] syncReceiptTimeout: 3
INFO     : GPTP [20:14:58:188] LINKSPEED_100MB - PHY delay
                    TX: 1044 | RX: 2133
INFO     : GPTP [20:14:58:188] LINKSPEED_1G - PHY delay
                    TX: 184 | RX: 382
INFO     : GPTP [20:14:58:188] neighborPropDelayThresh: 10000
INFO     : GPTP [20:14:58:188] syncReceiptThreshold: 8
ERROR    : GPTP [20:14:58:188] Using clock device: /dev/ptp0
STATUS   : GPTP [20:14:58:188] Starting PDelay
STATUS   : GPTP [20:14:58:188] Link Speed: 1000000 kb/sec
STATUS   : GPTP [20:14:58:221] AsCapable: Enabled
STATUS   : GPTP [20:14:59:409] New Grandmaster "2C:CF:67:FF:FE:63:28:3E" (previous "00:00:00:00:00:00:00:00")
STATUS   : GPTP [20:14:59:409] Switching to Master
```

Host side (Linux ptp4l)

When using ptp4l as the gPTP peer instead of AVnu gPTP, the port is not
expected to become AS Capable. Since ptp4l relies on software timestamp
processing, the peer delay measurement may exceed the configured
neighborPropDelayThresh.

As a result, gPTP reports the calculated round-trip propagation delay and
keeps the link in a non-AS Capable state. This behavior is expected and
indicates that the peer delay requirements for gPTP operation are not met.

Expected behavior when using ptp4l on the host:

- The Zephyr gPTP port does not transition to the AS Capable state.
- The measured peer delay may exceed the configured propagation delay threshold.
- The Zephyr device reports warning messages indicating that the calculated round-trip propagation delay exceeds the configured threshold. For example:
	```
	[00:08:20.703,000] <wrn> net_gptp: Not AS capable: 637167 ns > 100000 ns
	[00:08:21.706,000] <wrn> net_gptp: Not AS capable: 665614 ns > 100000 ns
	[00:08:22.709,000] <wrn> net_gptp: Not AS capable: 678573 ns > 100000 ns
	[00:08:23.712,000] <wrn> net_gptp: Not AS capable: 672890 ns > 100000 ns
	[00:08:24.715,000] <wrn> net_gptp: Not AS capable: 665123 ns > 100000 ns
	[00:08:25.718,000] <wrn> net_gptp: Not AS capable: 663982 ns > 100000 ns
	[00:08:26.721,000] <wrn> net_gptp: Not AS capable: 664345 ns > 100000 ns
	[00:08:27.724,000] <wrn> net_gptp: Not AS capable: 668521 ns > 100000 ns
	[00:08:28.727,000] <wrn> net_gptp: Not AS capable: 663676 ns > 100000 ns
	```
- Time synchronization is not established through the gPTP AS Capable state machine.

---

## Audio Sample

### Sample Application — `samples/drivers/i2s/i2s_record_playback_rcar`

This sample is used to test the R-Car Gen5 I2S driver by capturing audio from a codec into a RAM buffer and then playing the same buffer back through the codec.

#### Hardware connection:

* Connect Upper part of CN39 (3.5-mm stereo TRS jack) to headphone.
* Connect Lower part of CN39 (3.5-mm stereo TRS jack) to self-powered microphone (DC biased microphone), or to audio LINE-OUT port of your PC in case this microphone is not available.

![images/gen5/i2s_record_playback_rcar_hw_setup.png](images/gen5/i2s_record_playback_rcar_hw_setup.png)

#### Build command:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/drivers/i2s/i2s_record_playback_rcar
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Expected Output

![images/gen5/i2s_record_playback_rcar.png](images/gen5/i2s_record_playback_rcar.png)

The sample is console driven:
  * Type r to record CONFIG_RECORD_TIME seconds of audio (I2S RX).
  * Type p to play back the most recently recorded audio (I2S TX).
  * Type e to exit the sample.

### Sample Application — `samples/drivers/i2s/i2s_codec`

This sample demonstrates how to use an I2S driver in a simple processing of an audio stream. It configures and starts from memory buffer (sample sine wave) or from DMIC to record i2s data and send to codec with DMA.

#### Hardware connection:

* Connect Upper part of CN39 (3.5-mm stereo TRS jack) to headphone.

![images/gen5/i2s_codec_hw_setup.png](images/gen5/i2s_codec_hw_setup.png)

#### Build command:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/drivers/i2s/i2s_codec
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Expected Output

You should hear the sine wave played back in a continuous loop through the connected headphones.

---

## WATCHDOG Sample

**Note**: R-Car Gen5 provides a Back-up Buffer (BKBUF) supported at the SoC layer. It exposes no Zephyr API. Zephyr only calls its initialization during boot at `PRE_KERNEL_1` to enable access to the region. `wdt_basic_api` and `wdt_variables` need a variable that keeps its value after the watchdog reset so the reset cause can be reflected. R-Car Gen5 SRAM is not retained across a reset so these tests place that variable in the Back-up Buffer instead of the RAM noinit section. The overlay file of each test app enables the `backup_buffer` node so no extra step is required.

* [watchdog](https://docs.zephyrproject.org/latest/samples/drivers/watchdog/README.html#watchdog)

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/drivers/watchdog`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* [task-wdt](https://docs.zephyrproject.org/latest/samples/subsys/task_wdt/README.html#task-wdt)

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/subsys/task_wdt`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest wdt_basic_api (tests/drivers/watchdog/wdt_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/watchdog/wdt_basic_api`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest wdt_basic_reset_none (tests/drivers/watchdog/wdt_basic_reset_none):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/watchdog/wdt_basic_reset_none`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest wdt_variables (tests/drivers/watchdog/wdt_variables):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/watchdog/wdt_variables`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

---

## MBOX Sample

The following sample and test validate mailbox communication between two real-time Cortex-R52 (CR52) cores: Cluster 0 Core 0 and Cluster 0 Core 1.

### MBOX Data Sample — `samples/drivers/mbox_data`

The [MBOX Data](https://docs.zephyrproject.org/latest/samples/drivers/mbox_data/README.html) sample performs a ping-pong data transfer between two CR52 cores.

#### Hardware connection:

* Refer to [default UART connection](#default-uart-connection).

#### Build command:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/drivers/mbox_data --sysbuild
```

The build produces the following images:

* `build/mbox_data/zephyr/zephyr.srec`: main image for CR52 Cluster 0 Core 0
* `build/remote/zephyr/zephyr.srec`: remote image for CR52 Cluster 0 Core 1

**Flash command:** refer to [2. Flash Command](#2-flash-command) to load the main and remote images onto their respective CR52 cores.

#### Expected Output

Only the main core produces UART output through the [default UART connection](#default-uart-connection). A successful run ends with output similar to the following:

```
   Client received (on channel 63) value: 95
   Client send (on channel 63) value: 96
   Client received (on channel 63) value: 97
   Client send (on channel 63) value: 98
   Client received (on channel 63) value: 99
   mbox_data Client demo ended
```

### MBOX Data Test — `tests/drivers/mbox/mbox_data`

This ztest test suite validates mailbox data transmission between the two CR52 cores across four MBOX channels.

#### Hardware connection:

* Refer to [default UART connection](#default-uart-connection).

#### Build command:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/mbox/mbox_data --sysbuild
```

The build produces the following images:

* `build/mbox_data/zephyr/zephyr.srec`: main image for CR52 Cluster 0 Core 0
* `build/remote/zephyr/zephyr.srec`: remote image for CR52 Cluster 0 Core 1

**Flash command:** refer to [2. Flash Command](#2-flash-command) to load the main and remote images onto their respective CR52 cores.

#### Expected Output

Only the main core produces UART output through the [default UART connection](#default-uart-connection). The test passes when the UART output reports that all tests have succeeded.

---

## RPMsg Sample

### R-Car RPMsg Echo — `samples/boards/renesas/rpmsg_echo`

The Renesas R-Car RPMsg Echo sample uses OpenAMP to exchange echo messages between Linux and two real-time Cortex-R52 (CR52) cores. The sysbuild configuration creates two variants from the same application source:

* The userspace variant runs on CR52 Cluster 0 Core 0 and communicates with the Linux userspace OpenAMP RPMsg sample.
* The kernel-space variant runs on CR52 Cluster 0 Core 1 and communicates with the Linux kernel RPMsg sample.

#### Hardware connection:

* Refer to [default UART connection](#default-uart-connection).

#### Build command:

Build both variants with one sysbuild invocation:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/boards/renesas/rpmsg_echo --sysbuild
```

The build produces the following images:

* `build/rpmsg_echo/zephyr/rpmsg_echo.srec`: userspace image for CR52 Cluster 0 Core 0
* `build/rpmsg_echo_kernelspace/zephyr/rpmsg_echo_kernelspace_flash.srec`: kernel-space image for CR52 Cluster 0 Core 1, with the resource table omitted
* `build/rpmsg_echo_kernelspace/zephyr/rpmsg_echo_kernelspace.elf`: kernel-space ELF supplied to Linux remoteproc to describe the RPMsg resources

**Flash command:** refer to [2. Flash Command](#2-flash-command) to load the two S-record images onto their respective CR52 cores. Make the kernel-space ELF available to Linux remoteproc when running the kernel-space variant.

#### Expected Output

Each Zephyr variant waits for its corresponding Linux RPMsg client.

##### Userspace variant

The Zephyr image on CR52 Cluster 0 Core 0 echoes 99 `hello world!` messages followed by one `goodbye!` message from the Linux userspace OpenAMP sample:

```
*** Booting Zephyr OS build ... ***
<inf> rpmsg_echo: OpenAMP library version: ...
<inf> rpmsg_echo: Starting application threads!
<inf> rpmsg_echo: OpenAMP[remote] Linux responder demo started
<inf> rpmsg_echo: OpenAMP[remote] Linux sample client responder started
<inf> rpmsg_echo: [Linux sample client] incoming msg 1: hello world!
...
<inf> rpmsg_echo: [Linux sample client] incoming msg 99: hello world!
<inf> rpmsg_echo: [Linux sample client] incoming msg 100: goodbye!
<inf> rpmsg_echo: OpenAMP Linux sample client responder ended
```

##### Kernel-space variant

The Zephyr image on CR52 Cluster 0 Core 1 echoes 100 `hello world!` messages from the Linux `rpmsg_client_sample` driver:

```
*** Booting Zephyr OS build ... ***
<inf> rpmsg_echo: OpenAMP library version: ...
<inf> rpmsg_echo: Starting application threads!
<inf> rpmsg_echo: OpenAMP[remote] Linux responder demo started
<inf> rpmsg_echo: OpenAMP[remote] Linux sample client responder started
<inf> rpmsg_echo: [Linux sample client] incoming msg 1: hello world!
...
<inf> rpmsg_echo: [Linux sample client] incoming msg 99: hello world!
<inf> rpmsg_echo: [Linux sample client] incoming msg 100: hello world!
<inf> rpmsg_echo: OpenAMP Linux sample client responder ended
```

This is a one-shot sample. After one echo test, Zephyr destroys the RPMsg endpoint. Reset the corresponding CR52 core before running the Linux client to communicate with that core again.

---

## COUNTER Sample

The Counter driver uses the OS Timer (OSTM). R-Car X5H provides six OSTM channels (`ostm0` to `ostm5`). Each channel is a 32-bit up-counter with one compare register, which the driver uses either as the alarm (one alarm channel per device) or as the top value.

### Hardware Configuration

No external connection is required. The console uses the [default UART connection](#default-uart-connection).

#### DTS Node Reference

SoC-level nodes in `rcar_gen5_cr52.dtsi` / `r8a78000.dtsi`. All channels are **disabled by default**. Example for `ostm0`:

```dts
ostm0: timer@1c060000 {
    compatible = "renesas,rcar-ostm-counter";
    reg = <0x1c060000 0x24>;
    channel = <0>;
    interrupts = <GIC_SPI 648 IRQ_TYPE_EDGE IRQ_DEFAULT_PRIORITY>;
    interrupt-names = "overflow";
    clocks = <&scmi_clk R8A78000_SCMI_CLK_OSTM0>;
    status = "disabled";
};
```

Board-level setting in `rcar_ironhide_x5h_r8a78000_r52.dts` enables `ostm0`:

```dts
&ostm0 {
    status = "okay";
};
```

To use another channel, enable it in a board devicetree overlay, for example:

```dts
&ostm1 {
    status = "okay";
};
```

#### Driver Kconfig Parameters

| Config Symbol | Default | Description |
|---------------|---------|-------------|
| `CONFIG_COUNTER` | n | Enable the Counter driver subsystem. Set it in the application `prj.conf`. |
| `CONFIG_COUNTER_RENESAS_RCAR_OSTM` | y (auto) | Enable the R-Car OSTM Counter driver when a `renesas,rcar-ostm-counter` node is `okay`. Selects `CONFIG_USE_RCARSOC_DRV_OSTM` (OSTM driver in `hal_renesas`). |
| `CONFIG_COUNTER_INIT_PRIORITY` | 60 | Counter driver init priority (`PRE_KERNEL_1`) |

### Counter Alarm Sample — `samples/drivers/counter/alarm`

The [Counter Alarm](https://docs.zephyrproject.org/latest/samples/drivers/counter/alarm/README.html) sample sets an alarm on `ostm0` and doubles the alarm delay each time the alarm expires.

#### Hardware connection:

* Refer to [default UART connection](#default-uart-connection).

#### Build command:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/drivers/counter/alarm
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Expected Output

```
*** Booting Zephyr OS build wip_rcarsoc_20260930-60-g9d6b98fab820 ***
Counter alarm sample

Set alarm in 2 sec (133333332 ticks)
!!! Alarm !!!
Now: 2
Set alarm in 4 sec (266666664 ticks)
!!! Alarm !!!
Now: 6
Set alarm in 8 sec (533333328 ticks)
!!! Alarm !!!
Now: 14
Set alarm in 16 sec (1066666656 ticks)
!!! Alarm !!!
Now: 30
Set alarm in 32 sec (2133333312 ticks)
!!! Alarm !!!
Now: 62
Set alarm in 64 sec (4266666624 ticks)
!!! Alarm !!!
Now: 61
Set alarm in 63 sec (4238365952 ticks)
!!! Alarm !!!
Now: 60
Set alarm in 62 sec (4181764608 ticks)
```

> **Note:** The OSTM counter runs at about 66.67 MHz, so the 32-bit counter wraps after about 64.4 seconds. From the 64-second alarm onward, the doubled tick value overflows 32 bits, so the next delay becomes shorter (63 s, 62 s, ...), and `Now` shows the counter value after the counter wraps. This is the expected behavior of the sample.

### Counter Basic API Test — `tests/drivers/counter/counter_basic_api`

This ztest test suite validates the Counter API on all OSTM channels. The board overlay `tests/drivers/counter/counter_basic_api/boards/rcar_ironhide_x5h_r8a78000_r52.overlay` enables `ostm0` to `ostm5`.

#### Hardware connection:

* Refer to [default UART connection](#default-uart-connection).

#### Build command:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 tests/drivers/counter/counter_basic_api
```

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Expected Output

```
------ TESTSUITE SUMMARY START ------

SUITE PASS - 100.00% [counter_basic]: pass = 9, fail = 0, skip = 1, total = 10 duration = 9.035 seconds
 - PASS - [counter_basic.test_all_channels] duration = 0.793 seconds
 - PASS - [counter_basic.test_cancelled_alarm_does_not_expire] duration = 1.830 seconds
 - PASS - [counter_basic.test_late_alarm] duration = 0.613 seconds
 - PASS - [counter_basic.test_late_alarm_error] duration = 0.613 seconds
 - SKIP - [counter_basic.test_multiple_alarms] duration = 0.614 seconds
 - PASS - [counter_basic.test_set_top_value_with_alarm] duration = 1.267 seconds
 - PASS - [counter_basic.test_short_relative_alarm] duration = 0.619 seconds
 - PASS - [counter_basic.test_single_shot_alarm_notop] duration = 1.033 seconds
 - PASS - [counter_basic.test_single_shot_alarm_top] duration = 1.034 seconds
 - PASS - [counter_basic.test_valid_function_without_alarm] duration = 0.619 seconds

SUITE PASS - 100.00% [counter_no_callback]: pass = 1, fail = 0, skip = 0, total = 1 duration = 0.643 seconds
 - PASS - [counter_no_callback.test_set_top_value_without_alarm] duration = 0.643 seconds

------ TESTSUITE SUMMARY END ------

===================================================================
PROJECT EXECUTION SUCCESSFUL
```

> **Note:** `test_multiple_alarms` is skipped because each OSTM channel has only one alarm channel.
