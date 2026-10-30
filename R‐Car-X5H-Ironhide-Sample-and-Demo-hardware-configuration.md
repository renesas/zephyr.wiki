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

Currently, no direct flashing method is officially supported. However, the Zephyr binary can be loaded using an alternative method. Please contact us for further guidance.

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

### Overview

Ethernet on the Cortex-R52 goes through the **R-Switch3** (`rswitch3`) to one of two external PHYs. The application network interface (net_if) is one of the following:

| Data path | net_if device | DMA engine | How frames reach the PHY |
|-----------|---------------|------------|--------------------------|
| **R-Switch3 port** (default) | `port@4` or `port@5` | R-Switch3 GWCA0 (`gwca0`, Gateway CPU Agent) | GWCA0 ↔ R-Switch3 external port |
| **TSN-ES4** | `ethernet@c9c70000` (`tsnes4`) | TSN Endpoint Station channel 4 | TSN-ES4 ↔ R-Switch3 internal port 9 (`port9`) ↔ R-Switch3 external port |

Each data path can use either PHY, so there are four configurations per sample. The samples select them with the files on the `wip_rcarsoc` branch:

| Sample | R-Switch3 port, DP83869 | R-Switch3 port, Q32xx | TSN-ES4, DP83869 | TSN-ES4, Q32xx |
|--------|-------------------------|-----------------------|------------------|----------------|
| `samples/net/zperf` | snippet `rcar-x5h-eth-port5` | default | snippet `rcar-x5h-eth-port5` + `_tsnes4` overlay/conf | `_tsnes4` overlay/conf |
| `samples/net/dhcpv4_client` | default | snippet `rcar-x5h-eth-port4` | `_tsnes4` overlay/conf | `_tsnes4` overlay/conf + [extra overlay](#tsn-es4-on-the-q32xx-port-dhcpv4_client) |

The two data paths can also run at the same time, one per PHY. See [Using R-Switch3 and TSN-ES4 at the same time](#using-r-switch3-and-tsn-es4-at-the-same-time).

### Hardware Configuration

#### Board

- Renesas **R-Car Ironhide X5H** (rcar_ironhide_x5h_r8a78000_r52)
- External PHYs on the R-Switch3:

| PHY | R-Switch3 port | XPCS channel | MAC ↔ PHY interface | Line side | MDIO bus / address |
|-----|----------------|--------------|---------------------|-----------|--------------------|
| **TI DP83869** (`phy2`) | Port 5 (`port5`) | `pcs_ch5` | SGMII | 1000BASE-T (copper, RJ45) | `mdio4` / 2 |
| **Renesas Q32xx** (`phy1`) | Port 4 (`port4`) | `pcs_ch4` | USXGMII (10G) | 2500BASE-T1 (automotive single pair) | `mdio4` / 1 |

#### Ethernet Data Path

R-Switch3 port net_if, DP83869:

```
Zephyr net_if (port@5)
  -> GWCA0 (gwca0, R-Switch3 agent 13)
  -> R-Switch3 (rswitch3) Port 5 (port5, port@5)
  -> XPCS channel 5 (pcs_ch5, SGMII)
  -> Multi-Protocol PHY (mp_phy)
  -> TI DP83869 PHY (phy2, on mdio4, address 2)  -> 1000BASE-T
```

R-Switch3 port net_if, Q32xx:

```
Zephyr net_if (port@4)
  -> GWCA0 (gwca0, R-Switch3 agent 13)
  -> R-Switch3 (rswitch3) Port 4 (port4, port@4)
  -> XPCS channel 4 (pcs_ch4, USXGMII)
  -> Multi-Protocol PHY (mp_phy)
  -> Renesas Q32xx PHY (phy1, on mdio4, address 1)  -> 2500BASE-T1
```

TSN-ES4 net_if, DP83869:

```
Zephyr net_if (ethernet@c9c70000)
  -> TSN-ES4 (tsnes4)
  -> R-Switch3 internal Port 9 (port9, port@9)
  -> R-Switch3 (rswitch3) Port 5 (port5, port@5)
  -> XPCS channel 5 (pcs_ch5, SGMII)
  -> Multi-Protocol PHY (mp_phy)
  -> TI DP83869 PHY (phy2, on mdio4, address 2)  -> 1000BASE-T
```

TSN-ES4 net_if, Q32xx:

```
Zephyr net_if (ethernet@c9c70000)
  -> TSN-ES4 (tsnes4)
  -> R-Switch3 internal Port 9 (port9, port@9)
  -> R-Switch3 (rswitch3) Port 4 (port4, port@4)
  -> XPCS channel 4 (pcs_ch4, USXGMII)
  -> Multi-Protocol PHY (mp_phy)
  -> Renesas Q32xx PHY (phy1, on mdio4, address 1)  -> 2500BASE-T1
```

In the R-Switch3 port data path, the port itself is the net_if: the port node names its DMA engine with `renesas,gwca = <&gwca0>`. In the TSN-ES4 data path, the external port has no `renesas,gwca` and no net_if of its own. The R-Switch3 forwards the frames between the external port and port 9, which is wired to TSN-ES4 inside the SoC.

#### Required Connections

| PHY | Connection to link partner |
|-----|----------------------------|
| DP83869 | Standard RJ45 Ethernet cable to the host PC (or a switch). The link comes up at 1 Gbps. |
| Q32xx | 2500BASE-T1 automotive Ethernet cable to a 2500BASE-T1 link partner, for example a T1 ↔ BASE-T media converter connected to the host PC. The board PHY is configured as **master**, so the link partner must be **slave**. The link comes up at 2.5 Gbps. |

![Ethernet hardware connection](images/gen5/ethernet_hw_connection.svg)

- **Setup A (DP83869):** connect the host PC NIC directly to the board RJ45 port.
- **Setup B (Q32xx):** connect the host PC NIC to the BASE-T (RJ45) side of the media converter, and the 2500BASE-T1 side of the converter to the board T1 port. The host–converter link runs at 2.5 Gbps only if both the host NIC and the converter support 2.5GBASE-T. Otherwise it runs at 1 Gbps and limits the throughput to 1 Gbps.
- In both setups, connect a USB 2.0 Micro-B cable from the host PC to **CN44** for the Zephyr console/shell (see [Default UART connection](#default-uart-connection)).
- The connections are the same for both data paths. To use both PHYs at the same time, connect Setup A and Setup B to two different host NICs.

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

MAC address of the net_if: `74:90:50:48:DF:57` in all four configurations.

- R-Switch3 port net_if: set by `local-mac-address` on the port node, in the sample overlay or snippet.
- TSN-ES4 net_if: set by `local-mac-address` on `tsnes4` in the board DTS.

#### Driver Kconfig Parameters

TSN-ES driver:

| Config Symbol | Default | Range | Description |
|---------------|---------|-------|--------------|
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES` | y (auto) | — | Enable the Renesas TSN Endpoint Station (TSN-ES) Ethernet controller. Enabled when `tsnes4` is `okay`. |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_BUFFER_POOL_SIZE` | 3145728 | 65536–4194304 | Total DMA buffer pool size (bytes). The zperf `_tsnes4.conf` sets 786432 (256 RX + 256 TX buffers of 1536 bytes). |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_MAX_FRAME_SIZE` | 1522 | 64–9000 | Maximum Ethernet frame size (bytes) |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_RX_THREAD_PRIORITY` | 2 | — | RX descriptor processing thread priority |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_RX_THREAD_STACK` | 2048 | 1024–8192 | RX thread stack size (bytes). With `CONFIG_NET_TC_RX_COUNT=0`, it defaults to `CONFIG_NET_RX_STACK_SIZE` when that is larger. |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_DESCRIPTOR_CACHE_ALIGN` | 64 | — | Descriptor cache line alignment (bytes) |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_ENABLE_DMA_CACHE_OPS` | y | — | Clean and invalidate the frame buffers around DMA. Required because the buffer area (`ethuram`) is cacheable. The descriptors are in the uncached `ethdesc` area. |
| `CONFIG_ETH_RENESAS_RCARSOC_TSNES_CONFIG_LOOPBACK` | n | — | Configuration loopback mode for testing |

R-Switch3 driver:

| Config Symbol | Default | Range | Description |
|---------------|---------|-------|--------------|
| `CONFIG_ETH_RENESAS_RCARSOC_RSWITCH3` | y (auto) | — | Enable the R-Switch3 driver: switch fabric, external ports, TSN-ES internal ports and forwarding. Enabled when `rswitch3` is `okay`. Selects `CONFIG_PHY_RENESAS_PCS`. |
| `CONFIG_ETH_RENESAS_RSWITCH3_TIMEOUT` | 100000 | — | Register access timeout (us) |
| `CONFIG_ETH_RENESAS_RSWITCH3_INIT_PRIORITY` | 55 | — | R-Switch3 init priority (after MDIO/PHY, before `CONFIG_ETH_INIT_PRIORITY`) |
| `CONFIG_ETH_RENESAS_RSWITCH3_PORT` | y (auto) | — | One net_if per external port that has `renesas,gwca`. Enabled when a port and a GWCA are `okay`. Selects `CONFIG_ETH_RENESAS_RSWITCH3_GWCA`. With `CONFIG_NET_CHECKSUM_OFFLOAD`, the IPv4, TCP, UDP and ICMP (IPv4) checksums are computed and checked in hardware. |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA` | y (selected) | — | GWCA DMA engine |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_INIT_PRIORITY` | 56 | — | GWCA init priority. Must be higher than `CONFIG_ETH_RENESAS_RSWITCH3_INIT_PRIORITY`. |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_RX_THREAD_STACK_SIZE` | 2048 | — | GWCA RX thread stack size (bytes). Defaults to `CONFIG_NET_RX_STACK_SIZE` with `CONFIG_NET_TC_RX_COUNT=0`. |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_RX_THREAD_PRIORITY` | 2 | — | GWCA RX thread cooperative priority |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_RX_ZERO_COPY` | y | — | Pass the GWCA RX DMA buffer to the network stack without a copy |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_IRQ_DELAY_PRESCALER` | 0 | 0–1023 | GWCA interrupt delay base period: (value + 1) / GWCA clock. Used only when `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_RX_IRQ_DELAY` is not 0. |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_RX_IRQ_DELAY` | 0 | 0–4095 | RX interrupt coalescing delay, in prescaler periods. 0 disables it (lowest latency). |
| `CONFIG_ETH_RENESAS_RSWITCH3_GWCA_ENABLE_DMA_CACHE_OPS` | y | — | Cache clean/invalidate around GWCA descriptor and buffer accesses |

PCS, PHY and SoC options:

| Config Symbol | Default | Range | Description |
|---------------|---------|-------|--------------|
| `CONFIG_PHY_RENESAS_PCS` | y (selected) | — | Renesas Ethernet PCS (XPCS) channel driver |
| `CONFIG_PHY_RENESAS_PCS_TIMEOUT_US` | 100000 | — | PCS register access timeout during SerDes bring-up (us) |
| `CONFIG_PHY_TI_DP83869` | y (auto) | — | TI DP83869 PHY driver (enabled when `phy2` is `okay`) |
| `CONFIG_PHY_RENESAS_Q32XX` | y (auto) | — | Renesas Q32xx PHY driver (enabled when `phy1` is `okay`) |
| `CONFIG_RCAR_GEN5_R52_ITCM_NET_HOT_PATH` | n | — | Run the network per-packet path (sockets, UDP, TCP, IPv4, Ethernet L2, GWCA and TSN-ES drivers, net_pkt/net_buf, memcpy) from the R52 ITCM. Set by the zperf board config. |
| `CONFIG_RCAR_GEN5_R52_FAST_MEMCPY` | n | — | Optimized `memcpy()` for the Cortex-R52. Set by the zperf board config. |

#### DTS Node Reference

SoC-level nodes in `rcar_gen5_cr52.dtsi` (clocks, resets and interrupts are left out). All the Ethernet nodes are **disabled by default**:

```dts
/* Ethernet DMA memory: descriptors (uncached) and frame buffers */
ethdesc: memory@42a00000 {
    compatible = "zephyr,memory-region";
    reg = <0x42a00000 DT_SIZE_K(128)>;
    zephyr,memory-region = "ETHDESC";
    zephyr,memory-attr = <DT_MEM_ARM(ATTR_MPU_RAM_NOCACHE)>;
};

ethuram: memory@42a20000 {
    compatible = "zephyr,memory-region";
    reg = <0x42a20000 0x720000>;
    zephyr,memory-region = "ETHURAM";
};

mp_phy: mp_phy@c9a00000 {
    compatible = "renesas,rcar-mp-phy";
    status = "disabled";
};

eth_pcs: pcs@c9c50000 {
    compatible = "renesas,r8a78000-ether-pcs";
    status = "disabled";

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
    status = "disabled";

    gwca0: gwca@d {
        compatible = "renesas,rcarsoc-rswitch3-gwca";
        reg = <13>;
        renesas,tx-ring-size = <1024>;
        renesas,rx-ring-size = <256>;
        status = "disabled";
    };

    gwca1: gwca@e {
        compatible = "renesas,rcarsoc-rswitch3-gwca";
        reg = <14>;
        renesas,tx-ring-size = <1024>;
        renesas,rx-ring-size = <256>;
        status = "disabled";
    };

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

    /* Internal port wired to TSN-ES4 */
    port9: port@9 {
        compatible = "renesas,rcarsoc-rswitch3-port";
        reg = <9>;
        renesas,tsnes = <&tsnes4>;
        renesas,forward-ports = <BIT(5)>;   /* default: port5 / DP83869 */
        status = "disabled";
    };
};

/* TSN Endpoint Station channel 4 */
tsnes4: ethernet@c9c70000 {
    compatible = "renesas,rcarsoc-eth-tsnes";
    channel = <4>;
    status = "disabled";
};
```

Board-level settings in `rcar_ironhide_x5h_r8a78000_r52.dts` (MDIO bus, PHYs, port-to-PHY binding, TSN-ES4 MAC address):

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

&mp_phy {
    status = "disabled";
    interface-names = "pci0", "pci1", "ethernet", "usb";
    ref-use-pad = <0x0f>;
    ref-repeat-clk-en = <0x00>;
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

R-Switch3 port properties used by the samples:

| Property | Node | Description |
|----------|------|-------------|
| `renesas,gwca = <&gwca0>` | `port4` / `port5` | The port gets a net_if that sends and receives through GWCA0. Without it, the port is only brought up and forwarded (for example to TSN-ES4). |
| `local-mac-address` | `port4` / `port5` | MAC address of the port net_if |
| `renesas,tx-ring-size` / `renesas,rx-ring-size` | `gwca0` | Descriptors per TX/RX queue of the GWCA. Each descriptor reserves a frame buffer in `ethuram`. |
| `renesas,tsnes = <&tsnes4>` | `port9` | Port 9 is the internal port of TSN-ES4 |
| `renesas,forward-ports` | `port9` | Bitmask of the external ports that TSN-ES4 traffic is forwarded to and from (bit N = port N). Forwarding opens only to a port whose link is up. |

> The Ethernet nodes stay `disabled` at board level because not every application needs Ethernet. Each sample enables one configuration with its board overlay, a snippet, or the `_tsnes4` overlay, as described below.

#### Selecting the Data Path and PHY

##### R-Switch3 port net_if (default)

The default board overlay of each sample (`boards/rcar_ironhide_x5h_r8a78000_r52.overlay`) enables one R-Switch3 port with GWCA0. For example, `samples/net/dhcpv4_client` enables port5 (DP83869):

```dts
&rswitch3 {
    status = "okay";
};

&gwca0 {
    status = "okay";
};

&port5 {
    status = "okay";
    renesas,gwca = <&gwca0>;
    local-mac-address = [74 90 50 48 df 57];
};

&mp_phy {
    status = "okay";
};

&eth_pcs {
    status = "okay";
};

&pcs_ch5 {
    status = "okay";
};

&mdio4 {
    status = "okay";
};

&phy2 {
    status = "okay";
};
```

| Sample | Default port in the board overlay |
|--------|-----------------------------------|
| `samples/net/zperf` | port4 (Q32xx) |
| `samples/net/dhcpv4_client` | port5 (DP83869) |

To use the other PHY, add one of these snippets with `-S`. The snippet enables its own port with GWCA0, and disables the other port, PCS channel and PHY:

| Snippet | Enables | Disables |
|---------|---------|----------|
| `rcar-x5h-eth-port4` | `port4` (`renesas,gwca = <&gwca0>`, MAC `74:90:50:48:df:57`), `pcs_ch4`, `phy1` (Q32xx) | `port5`, `pcs_ch5`, `phy2` |
| `rcar-x5h-eth-port5` | `port5` (`renesas,gwca = <&gwca0>`, MAC `74:90:50:48:df:57`), `pcs_ch5`, `phy2` (DP83869) | `port4`, `pcs_ch4`, `phy1` |

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 <sample_path> -S rcar-x5h-eth-port4
```

##### TSN-ES4 net_if

Each sample has a `boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay` and `boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf`. Zephyr does not apply them automatically. Pass them with `EXTRA_DTC_OVERLAY_FILE` and `EXTRA_CONF_FILE`, on top of the default board files:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 <sample_path> -- \
    -DEXTRA_DTC_OVERLAY_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay \
    -DEXTRA_CONF_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf
```

The relative paths are resolved against the sample directory. The `_tsnes4` overlay:

- enables `tsnes4` and its internal port `port9`.
- deletes `renesas,gwca` from the external port, so the port has no net_if of its own and only forwards to port 9.
- disables `gwca0` again.

The external port, its PCS channel and its PHY stay as the default overlay or the snippet enabled them.

| Sample | Egress port of TSN-ES4 (`port9` `renesas,forward-ports`) |
|--------|----------------------------------------------------------|
| `samples/net/zperf` | `BIT(4) \| BIT(5)`: port4 (Q32xx) by default, port5 (DP83869) with `-S rcar-x5h-eth-port5` |
| `samples/net/dhcpv4_client` | `BIT(5)` (SoC default): port5 (DP83869). For Q32xx, see [TSN-ES4 on the Q32xx port (dhcpv4_client)](#tsn-es4-on-the-q32xx-port-dhcpv4_client). |

The zperf `_tsnes4` overlay also places the TSN-ES4 buffers and descriptors in RT-VRAM and sets 256 RX/TX descriptors. See [Board overlay](#board-overlay).

##### Checking the configuration in the boot log

| Configuration | Boot log lines |
|---------------|----------------|
| R-Switch3 port net_if | `Port 5 attached to GWCA0 (tx queue 0, rx queue 1)`<br>`Port 5: forwarding to agent mask 0x2000 opened` (0x2000 = agent 13 = GWCA0) |
| TSN-ES4 net_if | `Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:57, forward-ports mask 0x20` (the `renesas,forward-ports` value)<br>`Configured forwarding between agent 9 and external ports mask 0x20` (the port whose link is up: 0x20 = port5, 0x10 = port4) |
| Link | `rswitch_port: 5, link up: 1, speed: 32` (`speed: 32` = `LINK_FULL_1000BASE`, `speed: 64` = `LINK_FULL_2500BASE`) |

In the Zephyr shell, `net iface` shows the net_if device: `port@4` / `port@5` for an R-Switch3 port, `ethernet@c9c70000` for TSN-ES4.

---

### Software Setup (Host PC)

The host PC that is connected to the board needs the following software to run the Ethernet tests and to read the serial log (Ubuntu/Debian commands shown). Building the samples is not covered here, and it can be done on a different machine. See [Build and Flash Guideline](#build-and-flash-guideline).

| Software | Purpose | Needed by | Install |
|----------|---------|-----------|---------|
| Serial terminal (`minicom`, `picocom` or Tera Term) | Zephyr console and shell on CN44 (115200 8N1) | All | `sudo apt install minicom` |
| **iperf2** (`iperf` v2.0.10 or newer) | Throughput peer for zperf. **Do not use iperf3.** | zperf | `sudo apt install iperf` |
| DHCPv4 server (`dnsmasq`, or ISC `dhcpd`/`kea`) | Gives the board its IPv4 address | dhcpv4_client, zperf | `sudo apt install dnsmasq` |
| `iproute2` (`ip`) | Set the host NIC IP address, read interface counters | All | Installed by default |
| Wireshark / `tshark` | Capture frames on the host NIC | Optional | `sudo apt install wireshark` |

Check the tools:

```sh
iperf -v          # must show "iperf version 2.x"
dnsmasq --version
```

#### Host network setup

1. Give the host NIC connected to the board (or to the media converter) a static IP address. The router address in the test logs is the host itself: `192.168.28.1` in the DP83869 tests and `192.168.12.1` in the Q32xx tests.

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

For a static IP setup (no DHCP, see [IP address configuration](#ip-address-configuration)), only step 1 is needed. Use an address in the same subnet as the board address.

---

### Sample Application — `samples/net/zperf`

The [zperf](https://docs.zephyrproject.org/latest/samples/net/zperf/README.html) sample is a network benchmark tool. It measures TCP and UDP upload and download throughput against `iperf` on a host PC.

**Requirements**:

- Host PC with **iperf2** (not iperf3) and a serial terminal. See [Software Setup (Host PC)](#software-setup-host-pc).
- A DHCPv4 server on the host PC: the board config enables DHCPv4. See [Host network setup](#host-network-setup) and [IP address configuration](#ip-address-configuration).
- Wireshark on the host PC (optional)

**Board-specific files:**

- `samples/net/zperf/boards/rcar_ironhide_x5h_r8a78000_r52.conf`
- `samples/net/zperf/boards/rcar_ironhide_x5h_r8a78000_r52.overlay` (R-Switch3 port4 / Q32xx)
- `samples/net/zperf/boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf`
- `samples/net/zperf/boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay`

#### Build commands

R-Switch3 port, Q32xx (default):

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf
```

R-Switch3 port, DP83869:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -S rcar-x5h-eth-port5
```

TSN-ES4, Q32xx:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -- \
    -DEXTRA_DTC_OVERLAY_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay \
    -DEXTRA_CONF_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf
```

TSN-ES4, DP83869:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -S rcar-x5h-eth-port5 -- \
    -DEXTRA_DTC_OVERLAY_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay \
    -DEXTRA_CONF_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf
```

The same builds are listed in `samples/net/zperf/sample.yaml` as `sample.net.zperf.rcar_ironhide_x5h`, `.port5` and `.tsnes4`.

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Board config

`rcar_ironhide_x5h_r8a78000_r52.conf` (used by all four configurations):

```kconfig
CONFIG_NET_L2_ETHERNET=y
CONFIG_NET_STATISTICS=y
CONFIG_NET_CONFIG_MY_IPV4_ADDR=""
CONFIG_NET_CONFIG_PEER_IPV4_ADDR=""
CONFIG_NET_DHCPV4=y

# The IPv4 and IPv6 UDP/TCP servers of zperf take 4 contexts: leave room for
# the TCP connections under test.
CONFIG_NET_MAX_CONTEXTS=8

CONFIG_NET_PKT_RX_COUNT=512
CONFIG_NET_PKT_TX_COUNT=512
CONFIG_NET_BUF_RX_COUNT=512
CONFIG_NET_BUF_TX_COUNT=512
CONFIG_NET_BUF_DATA_SIZE=1536

CONFIG_NET_TX_STACK_SIZE=8192
CONFIG_NET_RX_STACK_SIZE=8192
CONFIG_NET_TCP_WORKQ_STACK_SIZE=8192
CONFIG_NET_MGMT_EVENT_STACK_SIZE=8192
CONFIG_NET_SOCKETS_SERVICE=y
CONFIG_NET_SOCKETS_SERVICE_STACK_SIZE=8192

# No traffic class threads: RX is processed on the GWCA RX thread and TX is
# pushed to the driver from the sending thread.
CONFIG_NET_TC_RX_COUNT=0
CONFIG_NET_TC_TX_COUNT=0

# Without TX traffic class threads, the whole send path runs on the zperf
# work queue.
CONFIG_ZPERF_WORK_Q_STACK_SIZE=8192
CONFIG_STACK_SENTINEL=y

# TCP window scaling (RFC 7323) for windows above 64 KB. Send window:
# rate x ACK delay of the test host (~1.5 Gbit/s x ~2 ms). Receive window:
# 2.4 Gbit/s x ~0.3 ms round trip.
CONFIG_NET_TCP_WINDOW_SCALE=y
CONFIG_NET_TCP_MAX_RECV_WINDOW_SIZE=131072
CONFIG_NET_TCP_MAX_SEND_WINDOW_SIZE=393216

# Largest UDP payload without IP fragmentation.
CONFIG_NET_ZPERF_MAX_PACKET_SIZE=1472

# GWCA RX interrupt coalescing: with the default 712.5 MHz GWCA clock this
# gives a 1 us base period and a 20 us delay.
CONFIG_ETH_RENESAS_RSWITCH3_GWCA_IRQ_DELAY_PRESCALER=712
CONFIG_ETH_RENESAS_RSWITCH3_GWCA_RX_IRQ_DELAY=20

# Network per-packet path and memcpy in the R52 ITCM
CONFIG_RCAR_GEN5_R52_ITCM_NET_HOT_PATH=y
CONFIG_RCAR_GEN5_R52_FAST_MEMCPY=y

# Tickless kernel with a 1 MHz tick: zperf paces UDP uploads per datagram
# instead of sending bursts once per tick.
CONFIG_SYS_CLOCK_TICKS_PER_SEC=1000000
```

`rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf` (TSN-ES4 only, added on top):

```kconfig
CONFIG_ETH_RENESAS_RCARSOC_TSNES_ENABLE_DMA_CACHE_OPS=y

# 512 frame buffers of 1536 bytes (256 RX + 256 TX slots) in RT-VRAM
CONFIG_ETH_RENESAS_RCARSOC_TSNES_BUFFER_POOL_SIZE=786432
```

#### Board overlay

`rcar_ironhide_x5h_r8a78000_r52.overlay` enables R-Switch3 port4 (Q32xx) with GWCA0, as in [R-Switch3 port net_if (default)](#r-switch3-port-net_if-default). It also moves the Ethernet DMA area to on-chip RT-VRAM:

```dts
/*
 * GWCA descriptors and frame buffers (.eth_ram) in on-chip RT-VRAM ch1
 * instead of DRAM: a cold cache line costs ~60 ns there instead of ~220 ns,
 * which the per-frame copies and descriptor accesses hit on every frame.
 */
/delete-node/ &ethuram;

/ {
    soc {
        ethuram: memory@12000000 {
            compatible = "zephyr,memory-region";
            reg = <0x12000000 DT_SIZE_M(1)>;
            zephyr,memory-region = "ETHURAM";
            status = "okay";
        };
    };
};

/* The GWCA DMA area is 1 MB of RT-VRAM: 256 RX + 256 TX slots of 1536 bytes. */
&gwca0 {
    renesas,tx-ring-size = <256>;
    renesas,rx-ring-size = <256>;
};
```

`rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay` switches the net_if to TSN-ES4. It forwards port 9 to both external ports, and splits the same 1 MB of RT-VRAM between the TSN-ES4 buffers and the uncached descriptor area:

```dts
&tsnes4 {
    status = "okay";
};

/* Forwarding opens only to the port whose link is up */
&port9 {
    status = "okay";
    renesas,forward-ports = <(BIT(4) | BIT(5))>;
};

&port4 {
    /delete-property/ renesas,gwca;
};

&port5 {
    /delete-property/ renesas,gwca;
};

&gwca0 {
    status = "disabled";
};

&ethuram {
    reg = <0x12000000 0xe0000>;
};

/delete-node/ &ethdesc;

/ {
    soc {
        ethdesc: memory@120e0000 {
            compatible = "zephyr,memory-region";
            reg = <0x120e0000 DT_SIZE_K(128)>;
            zephyr,memory-region = "ETHDESC";
            zephyr,memory-attr = <DT_MEM_ARM(ATTR_MPU_RAM_NOCACHE)>;
            status = "okay";
        };
    };
};

&tsnes4 {
    rx-queue-size = <256>;
    tx-queue-size = <256>;
};
```

#### IP address configuration

By default, the board gets its IPv4 address from a **DHCPv4** server (`CONFIG_NET_DHCPV4=y` in the board config). The test logs below use this setup.

To use a **static** address instead, create an extra config file, for example `static_ip.conf`, with addresses that match your bench:

```kconfig
CONFIG_NET_DHCPV4=n
CONFIG_NET_CONFIG_MY_IPV4_ADDR="10.239.136.215"
CONFIG_NET_CONFIG_PEER_IPV4_ADDR="10.239.136.1"
```

and add it to the build. With the TSN-ES4 configuration, list it after the `_tsnes4.conf` file:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -- -DEXTRA_CONF_FILE=<path>/static_ip.conf
# TSN-ES4
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/zperf -- \
    -DEXTRA_DTC_OVERLAY_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay \
    -DEXTRA_CONF_FILE="boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf;<path>/static_ip.conf"
```

Then give the host PC NIC an address in the same subnet, for example `10.239.136.1/24`.

#### Expected Boot Output

R-Switch3 port, DP83869 (port5 attached to GWCA0, link up at 1 Gbps):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.118,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.135,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.137,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.138,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.138,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.139,000] <inf> eth_rswitch3: Renesas R-Switch 3 GWCA0 initialized
[00:00:00.139,000] <inf> eth_rswitch3: Port 5 attached to GWCA0 (tx queue 0, rx queue 1)
*** Booting Zephyr OS build wip_rcarsoc_20260930-58-g81e228552bcd ***
[00:00:00.139,000] <inf> net_config: Initializing network
[00:00:00.139,000] <inf> net_config: Waiting interface 1 (0x102700a8) to be up...
[00:00:04.143,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:04.146,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:04.152,000] <inf> eth_rswitch3: Port 5: forwarding to agent mask 0x2000 opened
[00:00:04.152,000] <inf> net_config: Interface 1 (0x102700a8) coming up
[00:00:04.152,000] <inf> net_config: Running dhcpv4 client...
[00:00:04.252,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:04.252,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:09.171,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:09.171,000] <inf> net_config: IPv4 address: 192.168.28.29
[00:00:09.171,000] <inf> net_config: Lease time: 43200 seconds
[00:00:09.171,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:09.171,000] <inf> net_config: Router: 192.168.28.1
uart:~$
```

R-Switch3 port, Q32xx (port4 attached to GWCA0, link up at 2.5 Gbps):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.244,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.246,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.251,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.251,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.252,000] <inf> eth_rswitch3: Renesas R-Switch 3 GWCA0 initialized
[00:00:00.253,000] <inf> eth_rswitch3: Port 4 attached to GWCA0 (tx queue 0, rx queue 1)
*** Booting Zephyr OS build wip_rcarsoc_20260930-56-gb25ab5207c74 ***
[00:00:00.253,000] <inf> net_config: Initializing network
[00:00:00.253,000] <inf> net_config: Waiting interface 1 (0x1026fa88) to be up...
[00:00:01.262,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.263,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.266,000] <inf> eth_rswitch3: Port 4: forwarding to agent mask 0x2000 opened
[00:00:01.266,000] <inf> net_config: Interface 1 (0x1026fa88) coming up
[00:00:01.266,000] <inf> net_config: Running dhcpv4 client...
[00:00:01.366,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:01.366,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:07.273,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:07.273,000] <inf> net_config: IPv4 address: 192.168.12.29
[00:00:07.273,000] <inf> net_config: Lease time: 43200 seconds
[00:00:07.273,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:07.273,000] <inf> net_config: Router: 192.168.12.1
uart:~$
```

TSN-ES4, DP83869 (port 9 forwarded to port5, link up at 1 Gbps):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.118,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.135,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.137,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.138,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.138,000] <inf> eth_rswitch3: Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:57, forward-ports mask 0x30
[00:00:00.138,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.139,000] <inf> eth_tsnes: RAM init successful
[00:00:00.139,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.139,000] <inf> eth_tsnes: TSNES hardware modules initialized
*** Booting Zephyr OS build wip_rcarsoc_20260930-58-g81e228552bcd ***
[00:00:00.139,000] <inf> net_config: Initializing network
[00:00:00.139,000] <inf> net_config: Waiting interface 1 (0x10270570) to be up...
[00:00:04.143,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:04.146,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:04.152,000] <inf> eth_rswitch3: Configured forwarding between agent 9 and external ports mask 0x20
[00:00:04.152,000] <inf> net_config: Interface 1 (0x10270570) coming up
[00:00:04.152,000] <inf> net_config: Running dhcpv4 client...
[00:00:04.252,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:04.252,000] <inf> net_config: IPv6 address: 2001:db8::1
[00:00:05.159,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:05.159,000] <inf> net_config: IPv4 address: 192.168.28.29
[00:00:05.159,000] <inf> net_config: Lease time: 43200 seconds
[00:00:05.159,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:05.159,000] <inf> net_config: Router: 192.168.28.1
uart:~$
```

TSN-ES4, Q32xx (port 9 forwarded to port4, link up at 2.5 Gbps):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.244,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.246,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.251,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.251,000] <inf> eth_rswitch3: Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:57, forward-ports mask 0x30
[00:00:00.251,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.252,000] <inf> eth_tsnes: RAM init successful
[00:00:00.252,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.252,000] <inf> eth_tsnes: TSNES hardware modules initialized
*** Booting Zephyr OS build wip_rcarsoc_20260930-57-ga62818720f08 ***
[00:00:00.252,000] <inf> net_config: Initializing network
[00:00:00.252,000] <inf> net_config: Waiting interface 1 (0x10260358) to be up...
[00:00:01.262,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.263,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.266,000] <inf> eth_rswitch3: Configured forwarding between agent 9 and external ports mask 0x10
[00:00:01.266,000] <inf> net_config: Interface 1 (0x10260358) coming up
[00:00:01.266,000] <inf> net_config: Running dhcpv4 client...
[00:00:10.272,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:10.272,000] <inf> net_config: IPv4 address: 192.168.12.29
[00:00:10.272,000] <inf> net_config: Lease time: 43200 seconds
[00:00:10.272,000] <inf> net_config: Subnet: 255.255.255.0
[00:00:10.272,000] <inf> net_config: Router: 192.168.12.1
uart:~$
```

With the static IP configuration, the `Running dhcpv4 client...` / `net_dhcpv4` lines are replaced by `net_config: IPv4 address: <CONFIG_NET_CONFIG_MY_IPV4_ADDR>`.

#### Test Procedure

The examples below use these addresses. Replace them with the addresses on your own bench (run `net iface` in the Zephyr shell to check the board address):

| Item | DP83869 tests | Q32xx tests |
|------|---------------|-------------|
| Host PC (`<host_ip>`) | `192.168.28.1` | `192.168.12.1` |
| Board (`<board_ip>`) | `192.168.28.29` | `192.168.12.29` |
| Port | `5001` | `5001` |
| UDP rate (`<rate>`) | `1000M` | `2500M` |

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
- TCP uses 1460-byte packets (the TCP MSS on a 1500-byte MTU). UDP uses 1472-byte datagrams (the largest UDP payload without IP fragmentation, `CONFIG_NET_ZPERF_MAX_PACKET_SIZE=1472`). Pass `-l 1472` to `iperf` for UDP.
- `iperf -B <ip>` binds the iperf server to the given host IP. `-i 1 -e` prints a report every second with extra statistics.
- For UDP, the rate given to the client is the **offered** rate, not the achieved rate.
- Stop a zperf server with `zperf tcp download stop` or `zperf udp download stop` before you start a test of the other protocol.

The outputs below are from the **R-Switch3 port, DP83869** test.

**3. TCP Upload (board → host):**

Host PC (server, start first):

```sh
iperf -s -B <host_ip> -p 5001 -i 1 -e
```

Zephyr (client). Syntax: `zperf tcp upload <host_ip> <port> <duration_s> <packet_size>`

```
uart:~$ zperf tcp upload 192.168.28.1 5001 10 1460
Remote port is 5001
Connecting to 192.168.28.1
Duration:       10.00 s
Packet size:    1460 bytes
Rate:           10 Kbps
Starting...
-
Upload completed!
Duration:               10.00 s
Num packets:            625569
Num errors:             0 (retry or fail)
Rate:                   730.66 Mbps
```

Host side:

```
[  1] local 192.168.28.1%enx00e000609655 port 5001 connected with 192.168.28.29 port 47734 (sock=4) on 2026-10-30 13:42:37 (+07)
[ ID] Interval            Transfer    Bandwidth       Reads=Dist
...
[  1] 0.0000-9.9946 sec   871 MBytes   731 Mbits/sec  128986=127365:952:110:44:57:105:71:282
```

**4. TCP Download (host → board):**

Zephyr (server, start first). Syntax: `zperf tcp download <port>`

```
uart:~$ zperf tcp download 5001
TCP server started on port 5001
[00:00:42.817,000] <inf> net_zperf: Binding to 0.0.0.0
[00:00:42.817,000] <inf> net_zperf: Binding to 2001:db8::1
[00:00:42.817,000] <inf> net_zperf: Listening on port 5001
New TCP session started.
TCP session ended
 Duration:              10.01 s
 rate:                  946.79 Mbps
uart:~$ zperf tcp download stop
TCP server stopped
```

Host PC (client):

```
$ iperf -c 192.168.28.29 -p 5001 -t 10 -i 1 -e
[  1] local 192.168.28.1%enx00e000609655 port 40988 connected with 192.168.28.29 port 5001 (MSS=1460) (sock=3) (irtt/icwnd=1330/14) (ct=1.38 ms) on 2026-10-30 13:43:04 (+07)
[ ID] Interval            Transfer    Bandwidth       Write/Err  Rtry     Cwnd/RTT(var)        NetPwr
...
[  1] 0.0000-10.0100 sec  1.10 GBytes   947 Mbits/sec  9044/0          0      212K/1098(41) us  107853
```

**5. UDP Upload (board → host):**

Host PC (server, start first):

```sh
iperf -s -u -l 1472 -B <host_ip> -p 5001 -i 1 -e
```

Zephyr (client). Syntax: `zperf udp upload <host_ip> <port> <duration_s> <packet_size> <rate>`

```
uart:~$ zperf udp upload 192.168.28.1 5001 10 1472 1000M
Remote port is 5001
Connecting to 192.168.28.1
Duration:       10.00 s
Packet size:    1472 bytes
Rate:           1000.00 Mbps
Starting...
Rate:           1000.00 Mbps
Packet duration 11 us
-
Upload completed!
Statistics:             server  (client)
Duration:               9.99 s  (10.00 s)
Num packets:            909084  (909084)
Num packets out order:  0
Num packets lost:       106955
Jitter:                 16 us
Rate:                   944.87 Mbps     (1070.53 Mbps)
```

Host side:

```
[ ID] Interval            Transfer     Bandwidth        Jitter   Lost/Total  Latency avg/min/max/stdev PPS NetPwr
...
[  1] 0.0000-9.9970 sec  1.10 GBytes   945 Mbits/sec   0.017 ms 106955/909084 (12%) -/-/-/- ms 80237 pps
```

> **Note:** With a rate above 2147M, for example `zperf udp upload 192.168.12.1 5001 10 1472 2500M` in the Q32xx test, zperf prints a wrong value in the `Rate:` lines before the test starts (`Rate:           4293172.33 Mbps`). The zperf shell parses the rate into a 32-bit signed number, which overflows above 2147M. The `Statistics` printed at the end of the upload are the measured values.

**6. UDP Download (host → board):**

Zephyr (server, start first):

```
uart:~$ zperf udp download 5001
UDP server started on port 5001
[00:01:11.587,000] <inf> net_zperf: Binding to 0.0.0.0
[00:01:11.587,000] <inf> net_zperf: Binding to 2001:db8::1
[00:01:11.587,000] <inf> net_zperf: Listening on port 5001
New session started.
End of session!
 duration:              10.01 s
 received packets:      811610
 nb packets lost:       1389
 nb packets outorder:   0
 jitter:                        48 us
 rate:                  954.74 Mbps
uart:~$ zperf udp download stop
UDP server stopped
```

Host PC (client):

```
$ iperf -c 192.168.28.29 -u -b 1000M -l 1472 -p 5001 -t 10 -i 1 -e
...
[  1] 0.0000-10.0004 sec  1.11 GBytes   957 Mbits/sec  0/0    81297 pps
[  1] Server Report:
[ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
[  1] 0.0000-10.0106 sec  1.11 GBytes   955 Mbits/sec   0.048 ms 1389/811610 (0.17%)
```

The Zephyr shell prints loss, jitter and rate at `End of session!`. The host prints them in the `Server Report` line.

#### Test Results

Rates measured by zperf on the board with the commands above (10 s per test). The UDP rate offered by the client is 1000M for DP83869 and 2500M for Q32xx.

| Configuration | TCP Upload | TCP Download | UDP Upload | UDP Download |
|---------------|------------|--------------|------------|--------------|
| R-Switch3 port, DP83869 (1 Gbps) | 730.66 Mbps | 946.79 Mbps | 944.87 Mbps | 954.74 Mbps |
| R-Switch3 port, Q32xx (2.5 Gbps) | 714.84 Mbps | 1239.48 Mbps | 2115.20 Mbps | 2381.65 Mbps |
| TSN-ES4, DP83869 (1 Gbps) | 700.32 Mbps | 946.54 Mbps | 938.60 Mbps | 954.72 Mbps |
| TSN-ES4, Q32xx (2.5 Gbps) | 597.56 Mbps | 1037.65 Mbps | 1782.99 Mbps | 1918.05 Mbps |

---

### Sample Application — `samples/net/dhcpv4_client`

The [dhcpv4_client](https://docs.zephyrproject.org/latest/samples/net/dhcpv4_client/README.html) sample starts a DHCPv4 client and gets an IPv4 address from the DHCPv4 server. It prints the address, lease time, netmask and router to the serial console.

**Requirements**:

- DHCPv4 server (for example `dnsmasq`) on the host PC interface connected to the board. See [Host network setup](#host-network-setup).
- Wireshark on the host PC (optional)

**Board-specific files:**

- `samples/net/dhcpv4_client/boards/rcar_ironhide_x5h_r8a78000_r52.conf`
- `samples/net/dhcpv4_client/boards/rcar_ironhide_x5h_r8a78000_r52.overlay` (R-Switch3 port5 / DP83869, see [R-Switch3 port net_if (default)](#r-switch3-port-net_if-default))
- `samples/net/dhcpv4_client/boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf`
- `samples/net/dhcpv4_client/boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay`

**Board config (`rcar_ironhide_x5h_r8a78000_r52.conf`):**

```kconfig
CONFIG_NET_L2_ETHERNET=y
```

**Board config (`rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf`):**

```kconfig
CONFIG_ETH_RENESAS_RCARSOC_TSNES_ENABLE_DMA_CACHE_OPS=y
```

**TSN-ES4 overlay (`rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay`):**

```dts
&tsnes4 {
    status = "okay";
};

&port9 {
    status = "okay";
};

&port5 {
    /delete-property/ renesas,gwca;
};

&gwca0 {
    status = "disabled";
};
```

#### Build commands

R-Switch3 port, DP83869 (default):

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client
```

R-Switch3 port, Q32xx:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client -S rcar-x5h-eth-port4
```

TSN-ES4, DP83869:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client -- \
    -DEXTRA_DTC_OVERLAY_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay \
    -DEXTRA_CONF_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf
```

The default, `.port4` and `.tsnes4` builds are also listed in `samples/net/dhcpv4_client/sample.yaml`.

##### TSN-ES4 on the Q32xx port (dhcpv4_client)

The dhcpv4_client `_tsnes4` overlay keeps the SoC default `renesas,forward-ports = <BIT(5)>` on `port9`, so TSN-ES4 uses port5 (DP83869). To use port4 (Q32xx), add your own overlay after it. Create, for example, `tsnes4_port4.overlay`:

```dts
/* TSN-ES4 (port9) egress on port4 (Q32xx) instead of port5 (DP83869) */

&port9 {
    renesas,forward-ports = <BIT(4)>;
};

&port4 {
    status = "okay";
    /delete-property/ renesas,gwca;
};

&pcs_ch4 {
    status = "okay";
};

&phy1 {
    status = "okay";
};

&port5 {
    status = "disabled";
    /delete-property/ renesas,gwca;
};

&pcs_ch5 {
    status = "disabled";
};

&phy2 {
    status = "disabled";
};
```

and build with both overlays:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client -- \
    -DEXTRA_DTC_OVERLAY_FILE="boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.overlay;<path>/tsnes4_port4.overlay" \
    -DEXTRA_CONF_FILE=boards/rcar_ironhide_x5h_r8a78000_r52_tsnes4.conf
```

Do not combine `-S rcar-x5h-eth-port4` with the dhcpv4_client `_tsnes4` overlay. The snippet attaches port4 to GWCA0, which the `_tsnes4` overlay disables.

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Expected Output

R-Switch3 port, DP83869:

```
[00:00:00.001,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.118,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.153,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.157,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.159,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.159,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.161,000] <inf> eth_rswitch3: Renesas R-Switch 3 GWCA0 initialized
[00:00:00.162,000] <inf> eth_rswitch3: Port 5 attached to GWCA0 (tx queue 0, rx queue 1)
*** Booting Zephyr OS build wip_rcarsoc_20260930-58-g81e228552bcd ***
[00:00:00.162,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.162,000] <inf> net_dhcpv4_client_sample: Start on port@5: index=1
[00:00:03.674,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:03.678,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:03.684,000] <inf> eth_rswitch3: Port 5: forwarding to agent mask 0x2000 opened
[00:00:08.686,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:08.691,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:08.691,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:08.691,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.28.29
[00:00:08.691,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:08.691,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.28.1
[00:00:08.691,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

`net iface` then shows the port net_if, with the hardware checksum offload and the PHY of the port:

```
uart:~$ net iface
Default interface: 1


Interface eth0 (0x1024aba0) (Ethernet) [1]
===================================
Link addr : 74:90:50:48:DF:57
MTU       : 1500
Flags     : AUTO_START,IPv4
Device    : port@5 (0x10233ce8)
Status    : oper=UP, admin=UP, carrier=ON
Ethernet capabilities supported:
	TX checksum offload
	RX checksum offload
	100 Mbits
	1 Gbits
	2.5 Gbits
Ethernet PHY device: ethernet-phy@2 (0x10233c70)
Ethernet link speed: 1 Gbits full-duplex
IPv4 unicast addresses (max 1):
	192.168.28.29/255.255.255.0 DHCP preferred
IPv4 multicast addresses (max 2):
	224.0.0.1
IPv4 gateway : 192.168.28.1
DHCPv4 lease time : 43200
DHCPv4 renew time : 21600
DHCPv4 server     : 192.168.28.1
DHCPv4 requested  : 192.168.28.29
DHCPv4 state      : bound
DHCPv4 attempts   : 1
DHCPv4 state      : bound
```

R-Switch3 port, Q32xx:

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.364,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.368,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.376,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.376,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.378,000] <inf> eth_rswitch3: Renesas R-Switch 3 GWCA0 initialized
[00:00:00.379,000] <inf> eth_rswitch3: Port 4 attached to GWCA0 (tx queue 0, rx queue 1)
*** Booting Zephyr OS build wip_rcarsoc_20260930-54-g264b135b9fda ***
[00:00:00.379,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.379,000] <inf> net_dhcpv4_client_sample: Start on port@4: index=1
[00:00:01.402,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.404,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.407,000] <inf> eth_rswitch3: Port 4: forwarding to agent mask 0x2000 opened
[00:00:18.413,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:18.418,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:18.418,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:18.418,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.12.29
[00:00:18.418,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:18.418,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.12.1
[00:00:18.418,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

TSN-ES4, DP83869:

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.118,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.152,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.156,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.158,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.158,000] <inf> eth_rswitch3: Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:57, forward-ports mask 0x20
[00:00:00.158,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.189,000] <inf> eth_tsnes: RAM init successful
[00:00:00.189,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.189,000] <inf> eth_tsnes: TSNES hardware modules initialized
*** Booting Zephyr OS build wip_rcarsoc_20260930-55-gc59c1b6ffc7d ***
[00:00:00.189,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.189,000] <inf> net_dhcpv4_client_sample: Start on ethernet@c9c70000: index=1
[00:00:03.673,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:03.677,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:03.683,000] <inf> eth_rswitch3: Configured forwarding between agent 9 and external ports mask 0x20
[00:00:03.684,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:03.688,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:03.688,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:03.688,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.28.29
[00:00:03.688,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:03.688,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.28.1
[00:00:03.688,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

TSN-ES4, Q32xx (with `tsnes4_port4.overlay`):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 1 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.364,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.368,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.376,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.376,000] <inf> eth_rswitch3: Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:57, forward-ports mask 0x10
[00:00:00.376,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.407,000] <inf> eth_tsnes: RAM init successful
[00:00:00.407,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.407,000] <inf> eth_tsnes: TSNES hardware modules initialized
*** Booting Zephyr OS build wip_rcarsoc_20260930-55-gf9f16d182133 ***
[00:00:00.407,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.407,000] <inf> net_dhcpv4_client_sample: Start on ethernet@c9c70000: index=1
[00:00:01.402,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.404,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.407,000] <inf> eth_rswitch3: Configured forwarding between agent 9 and external ports mask 0x10
[00:00:17.413,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:17.418,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:17.418,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:17.418,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.12.29
[00:00:17.418,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:17.418,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.12.1
[00:00:17.418,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

> **Note:** The warning `DHCP server provided more DNS servers than can be saved` is harmless. It does not affect DHCPv4.

A Wireshark capture on the host, filtered on `eth.addr == 74:90:50:48:DF:57` (the MAC address of the net_if), shows the DHCP Discover/Request frames on the wire, sent from `RenesasE_48:df:57 (74:90:50:48:df:57)`.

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

### Using R-Switch3 and TSN-ES4 at the same time

An R-Switch3 port net_if and the TSN-ES4 net_if can run at the same time, one on each PHY. Zephyr then has two network interfaces. The `wip_rcarsoc` branch has no ready-made overlay for this setup. Add your own overlay and config file on top of the default board files of the sample. The example below uses `samples/net/dhcpv4_client`, which starts a DHCPv4 client on every interface.

**Requirements:**

- Both PHYs connected to the host PC at the same time, on two different host NICs: Setup A and Setup B in [Required Connections](#required-connections).
- A DHCPv4 server on each host NIC, in two different subnets (`192.168.28.0/24` and `192.168.12.0/24` in the logs below). With `dnsmasq`, add an `interface=` and a `dhcp-range=` line per NIC (see [Host network setup](#host-network-setup)).

**Rules for the overlay:**

- The R-Switch3 port net_if keeps `renesas,gwca = <&gwca0>` and `gwca0` stays `okay`.
- The TSN-ES4 port has no `renesas,gwca`, and `port9` `renesas,forward-ports` selects only that port.
- `tsnes4` needs its own MAC address, different from the port net_if address. The board DTS gives `tsnes4` the same address as the sample overlays give the port (`74:90:50:48:df:57`).
- Enable the PCS channel and the PHY of both ports.

**Config file (`common.conf`):** both net_ifs need an IPv4 address.

```kconfig
# One GWCA net_if and one TSN-ES net_if, both running a DHCPv4 client
CONFIG_NET_IF_MAX_IPV4_COUNT=2
```

#### R-Switch3 port on DP83869, TSN-ES4 on Q32xx

The default dhcpv4_client overlay already enables port5 (DP83869) with GWCA0. `common.overlay` adds TSN-ES4 on port4 (Q32xx):

```dts
/* GWCA0 on port5 (DP83869) and TSN-ES4 on port4 (Q32xx) at the same time */

&tsnes4 {
    status = "okay";
    local-mac-address = [74 90 50 48 df 58];
};

&port9 {
    status = "okay";
    renesas,forward-ports = <BIT(4)>;
};

&port4 {
    status = "okay";
};

&pcs_ch4 {
    status = "okay";
};

&phy1 {
    status = "okay";
};
```

#### R-Switch3 port on Q32xx, TSN-ES4 on DP83869

`common.overlay` moves GWCA0 to port4 (Q32xx) and leaves port5 (DP83869) to TSN-ES4:

```dts
/* GWCA0 on port4 (Q32xx) and TSN-ES4 on port5 (DP83869) at the same time */

&port4 {
    status = "okay";
    renesas,gwca = <&gwca0>;
    local-mac-address = [74 90 50 48 df 57];
};

&pcs_ch4 {
    status = "okay";
};

&phy1 {
    status = "okay";
};

&tsnes4 {
    status = "okay";
    local-mac-address = [74 90 50 48 df 58];
};

&port9 {
    status = "okay";
    renesas,forward-ports = <BIT(5)>;
};

&port5 {
    status = "okay";
    /delete-property/ renesas,gwca;
    /delete-property/ local-mac-address;
};
```

#### Build command

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 samples/net/dhcpv4_client -- \
    -DEXTRA_DTC_OVERLAY_FILE=<path>/common.overlay \
    -DEXTRA_CONF_FILE=<path>/common.conf
```

Do not add a snippet or the `_tsnes4` overlay to this build.

**Flash command:** refer to [2. Flash Command](#2-flash-command).

#### Expected Output

R-Switch3 port on DP83869 (`eth0`, `port@5`), TSN-ES4 on Q32xx (`eth1`, `ethernet@c9c70000`):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 2 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.225,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.465,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.499,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.503,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.511,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.511,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.513,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.513,000] <inf> eth_rswitch3: Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:58, forward-ports mask 0x10
[00:00:00.513,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.515,000] <inf> eth_rswitch3: Renesas R-Switch 3 GWCA0 initialized
[00:00:00.516,000] <inf> eth_rswitch3: Port 5 attached to GWCA0 (tx queue 0, rx queue 1)
[00:00:00.547,000] <inf> eth_tsnes: RAM init successful
[00:00:00.547,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.547,000] <inf> eth_tsnes: TSNES hardware modules initialized
*** Booting Zephyr OS build wip_rcarsoc_20260930-58-g7106d4e340b4 ***
[00:00:00.548,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.548,000] <inf> net_dhcpv4_client_sample: Start on port@5: index=1
[00:00:00.548,000] <inf> net_dhcpv4_client_sample: Start on ethernet@c9c70000: index=2
[00:00:01.503,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.505,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.508,000] <inf> eth_rswitch3: Configured forwarding between agent 9 and external ports mask 0x10
[00:00:04.684,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:04.688,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:04.694,000] <inf> eth_rswitch3: Port 5: forwarding to agent mask 0x2000 opened
[00:00:07.698,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:07.703,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:07.703,000] <inf> net_dhcpv4: Received: 192.168.28.29
[00:00:07.703,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.28.29
[00:00:07.703,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:07.703,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.28.1
[00:00:07.703,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
[00:00:15.708,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:15.711,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:15.711,000] <inf> net_dhcpv4: Received: 192.168.12.30
[00:00:15.711,000] <inf> net_dhcpv4_client_sample:    Address[2]: 192.168.12.30
[00:00:15.711,000] <inf> net_dhcpv4_client_sample:     Subnet[2]: 255.255.255.0
[00:00:15.711,000] <inf> net_dhcpv4_client_sample:     Router[2]: 192.168.12.1
[00:00:15.711,000] <inf> net_dhcpv4_client_sample: Lease time[2]: 43200 seconds
uart:~$ net iface
Default interface: 1


Interface eth0 (0x1024d720) (Ethernet) [1]
===================================
Link addr : 74:90:50:48:DF:57
MTU       : 1500
Flags     : AUTO_START,IPv4
Device    : port@5 (0x10236110)
Status    : oper=UP, admin=UP, carrier=ON
Ethernet capabilities supported:
        TX checksum offload
        RX checksum offload
        100 Mbits
        1 Gbits
        2.5 Gbits
Ethernet PHY device: ethernet-phy@2 (0x10236098)
Ethernet link speed: 1 Gbits full-duplex
IPv4 unicast addresses (max 1):
        192.168.28.29/255.255.255.0 DHCP preferred
IPv4 multicast addresses (max 2):
        224.0.0.1
IPv4 gateway : 192.168.28.1
DHCPv4 lease time : 43200
DHCPv4 renew time : 21600
DHCPv4 server     : 192.168.28.1
DHCPv4 requested  : 192.168.28.29
DHCPv4 state      : bound
DHCPv4 attempts   : 1
DHCPv4 state      : bound

Interface eth1 (0x1024d7b0) (Ethernet) [2]
===================================
Link addr : 74:90:50:48:DF:58
MTU       : 1500
Flags     : AUTO_START,IPv4
Device    : ethernet@c9c70000 (0x10236138)
Status    : oper=UP, admin=UP, carrier=ON
Ethernet capabilities supported:
        10 Mbits
        100 Mbits
        1 Gbits
        2.5 Gbits
Ethernet PHY device: <none> (0)
IPv4 unicast addresses (max 1):
        192.168.12.30/255.255.255.0 DHCP preferred
IPv4 multicast addresses (max 2):
        224.0.0.1
IPv4 gateway : 192.168.12.1
DHCPv4 lease time : 43200
DHCPv4 renew time : 21600
DHCPv4 server     : 192.168.12.1
DHCPv4 requested  : 192.168.12.30
DHCPv4 state      : bound
DHCPv4 attempts   : 1
DHCPv4 state      : bound
```

R-Switch3 port on Q32xx (`eth0`, `port@4`), TSN-ES4 on DP83869 (`eth1`, `ethernet@c9c70000`):

```
[00:00:00.000,000] <inf> phy_renesas_pcs: Renesas PCS block: released module standby for 2 channel(s)
[00:00:00.124,000] <inf> phy_renesas_pcs: Renesas PCS Channel 4 initialized
[00:00:00.225,000] <inf> phy_renesas_pcs: Renesas PCS Channel 5 initialized
[00:00:00.465,000] <inf> phy_renesas_q32xx: PHY Q32XX initialized
[00:00:00.499,000] <inf> phy_ti_dp83869: PHY TI DP83869 initialized
[00:00:00.503,000] <inf> eth_rswitch3: Initializing physical ETHA port 4 with mode 'usxgmii'
[00:00:00.511,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 0, speed: 0
[00:00:00.511,000] <inf> eth_rswitch3: Initializing physical ETHA port 5 with mode 'sgmii'
[00:00:00.513,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 0, speed: 0
[00:00:00.513,000] <inf> eth_rswitch3: Agent 9: internal port for ethernet@c9c70000, MAC 74:90:50:48:df:58, forward-ports mask 0x20
[00:00:00.513,000] <inf> eth_rswitch3: Renesas R-Switch 3 initialized
[00:00:00.515,000] <inf> eth_rswitch3: Renesas R-Switch 3 GWCA0 initialized
[00:00:00.516,000] <inf> eth_rswitch3: Port 4 attached to GWCA0 (tx queue 0, rx queue 1)
[00:00:00.547,000] <inf> eth_tsnes: RAM init successful
[00:00:00.547,000] <inf> eth_tsnes: MAC Loopback disabled
[00:00:00.547,000] <inf> eth_tsnes: TSNES hardware modules initialized
*** Booting Zephyr OS build wip_rcarsoc_20260930-58-g7106d4e340b4 ***
[00:00:00.548,000] <inf> net_dhcpv4_client_sample: Run dhcpv4 client
[00:00:00.548,000] <inf> net_dhcpv4_client_sample: Start on port@4: index=1
[00:00:00.548,000] <inf> net_dhcpv4_client_sample: Start on ethernet@c9c70000: index=2
[00:00:01.503,000] <inf> eth_rswitch3: rswitch_port: 4, link up: 1, speed: 64
[00:00:01.505,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:01.508,000] <inf> eth_rswitch3: Port 4: forwarding to agent mask 0x2000 opened
[00:00:04.155,000] <inf> eth_rswitch3: rswitch_port: 5, link up: 1, speed: 32
[00:00:04.159,000] <inf> eth_rswitch3: rswitch3_etha_wait_link_verification successful
[00:00:04.165,000] <inf> eth_rswitch3: Configured forwarding between agent 9 and external ports mask 0x20
[00:00:10.171,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:10.174,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:10.174,000] <inf> net_dhcpv4: Received: 192.168.28.30
[00:00:10.174,000] <inf> net_dhcpv4_client_sample:    Address[2]: 192.168.28.30
[00:00:10.174,000] <inf> net_dhcpv4_client_sample:     Subnet[2]: 255.255.255.0
[00:00:10.174,000] <inf> net_dhcpv4_client_sample:     Router[2]: 192.168.28.1
[00:00:10.174,000] <inf> net_dhcpv4_client_sample: Lease time[2]: 43200 seconds
[00:00:16.180,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:16.184,000] <wrn> net_dhcpv4: DHCP server provided more DNS servers than can be saved
[00:00:16.184,000] <inf> net_dhcpv4: Received: 192.168.12.29
[00:00:16.184,000] <inf> net_dhcpv4_client_sample:    Address[1]: 192.168.12.29
[00:00:16.184,000] <inf> net_dhcpv4_client_sample:     Subnet[1]: 255.255.255.0
[00:00:16.184,000] <inf> net_dhcpv4_client_sample:     Router[1]: 192.168.12.1
[00:00:16.184,000] <inf> net_dhcpv4_client_sample: Lease time[1]: 43200 seconds
```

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
