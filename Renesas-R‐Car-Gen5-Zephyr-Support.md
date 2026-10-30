# Table of contents

- [Table of contents](#table-of-contents)
- [Overview](#overview)
  - [System Requirements](#system-requirements)
  - [Supported Devices List](#supported-devices-list)
  - [Supported Boards List](#supported-boards-list)
  - [HWIP and Driver List](#hwip-and-driver-list)
- [Migration Guide](#migration-guide)
  - [DMA](#dma)
  - [Clock Control](#clock-control)
- [Samples](#samples)
- [Limitations](#limitations)
- [Next Release](#next-release)

---

# Overview

This page describes the content of R-Car X5H Automotive System-on-Chip (SoC) Zephyr components, restrictions, and points for caution. <br>
This product is a Beta version of a product under development. Please read the following notes carefully before using this product.

## System Requirements

**Note:** This release version is currently supported on https://docs.zephyrproject.org/4.4.0.

**Zephyr Development Environments**

For development environment setup, please refer to the [Getting started](https://docs.zephyrproject.org/4.4.0/develop/getting_started/index.html) for Zephyr v4.4.0.

For getting the Zephyr source code step, please use the following command instead of the default west initialization command to get [wip_rcarsoc][wip_rcarsoc branch] repository:

- **Replace**: west init ~/zephyrproject,
- **by**: west init -m https://github.com/renesas/zephyr.git --mr wip_rcarsoc

**Work In Progress (WIP) branch**

| Branch name | Information |
| ------ | ------ |
| [ZephyrOS:wip_rcarsoc][wip_rcarsoc branch] | Includes Zephyr OS, device drivers, board support, and related components.|
| [hal_renesas:wip_rcarsoc][wip_rcarsoc HAL branch] | Includes the HAL layer of Renesas R-Car X5H SoC source code |

Release tag: https://github.com/renesas/zephyr/tree/wip_rcarsoc_20261030

## Supported Devices List

| Group name    | Chip Part Number/SoC Name |
| ------------- | ------------------------- |
| R-Car X5H     | r8a78000                  |

## Supported Boards List

| Board name (Zephyr board name) | Status | Samples and Demo hardware connection |
| ------------------------------ | ------ | ----- |
| R-Car X5H Ironhide | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] |

## HWIP and Driver List

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports (PFC/GPIO) | [GPIO][GPIO] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| I/O Ports (PFC/GPIO) | [Pinctrl][Pinctrl] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| SCIF (UART) | [UART][UART]| Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| Generic Timer | [System Timer][System Timer] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| Clock Controller | [Clock Control][Clock Control] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| I2C | [I2C][I2C] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| RT-DMAC <br> SYS-DMAC <br> Audio-DMAC <br> SCP-DMAC | [DMA][DMA] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| SSIU <br> SSI <br> ADG | [I2S][I2S] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| AK4619 | [Audio Codec][CODEC] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| TSNES <br> RSW3 <br> ETH-PCS | [Ethernet][Ethernet] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| MDIO | [MDIO][MDIO] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| DP83869 (Texas Instruments) | [Ethernet PHY][ETH-PHY] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Multi Protocol PHY | MISC Driver | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| Q32xx | [Ethernet PHY][ETH-PHY] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| WWDT | [Watchdog][Watchdog] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| - | [Power Management (Power Domain)][Power Domain] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| - | [Power Management (System Power)][System Power] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| Reset Controller | [Reset Controller][Reset Controller] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| - | [ARM System Control and Management Interface (SCMI)][ARM SCMI] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| MFIS | [MBOX] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch and [Upstream Zephyr][Upstream]| All available devices |
| - | [RPMsg (OpenAMP)] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| gPTP | [PTP Clock] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| OSTM | [Counter][Counter] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | All available devices |
| - | Renesas Zephyr OSAL | The OS Abstraction Layer for Zephyr enables migration of upper software layers to Zephyr without code changes. Please contact us for this software component. | All available devices |

# Migration Guide

This section provides guidance for migrating from the [Beta1 Release][Beta1 Release] to the [Beta2 Release][Beta2 Release], including key breaking changes and the required updates to maintain compatibility.

## DMA Driver

### Background

On R-Car Gen5 SoCs, the data cache is now enabled by default. Applications using DMA with buffers located in cacheable memory must perform explicit cache maintenance to ensure data coherency between the CPU and DMA devices.

Without proper cache maintenance:

- For memory-to-device transfers, data modified by the CPU may remain in the data cache and not be visible to the DMA device.
- For device-to-memory transfers, the CPU may read stale data from the cache instead of the latest data written to memory by the DMA device.

Applications using DMA with cacheable memory must therefore perform the
appropriate cache maintenance operations when transferring buffer ownership between the CPU and DMA device.

### Application Migration

For memory-to-device transfers, flush the DMA buffer using `sys_cache_data_flush_range()` before starting the transfer. This ensures that data written by the CPU is visible to the DMA device.

For device-to-memory transfers, invalidate the DMA buffer using `sys_cache_data_invd_range()` after the transfer completes and before accessing the buffer from the CPU. This ensures that the CPU reads the latest data written by the DMA device.

For example:

```c
#include <zephyr/cache.h>

/*
 * Memory-to-device transfer:
 *
 * Flush the cache before starting DMA so that the DMA device sees the latest
 * data written by the CPU.
 */
ret = sys_cache_data_flush_range(tx->buf, tx->size);
if (ret != 0) {
        return ret;
}

ret = dma_config(dma->dev, dma->channel, &dma_cfg);
if (ret != 0) {
        return ret;
}

ret = dma_start(dma->dev, dma->channel);
if (ret != 0) {
	return ret;
}

/*
 * Device-to-memory transfer:
 *
 * Invalidate the cache after DMA completes so that the CPU sees the latest
 * data written by the DMA device.
 */

int dma_data_rx_complete() {
	validate_status();

	ret = sys_cache_data_invd_range(rx->buf, rx->size);
	if (ret != 0) {
	      return ret;
	}

	process_received_data(rx->buf, rx->size);
}
```

### Verification

After migration, verify DMA transfers in *both directions*

1. For a *memory-to-device* transfer, confirm that data modified by the CPU before starting DMA is *correctly received* by the DMA device.
2. For a device-to-memory transfer confirm that the CPU reads *the latest data* written by the DMA device after the transfer completes.
3. Confirm that DMA transfers complete without data corruption or stale data when using buffers located in cacheable memory.

## Clock Control Driver

### Background

This guide describes the R-Car Gen5 clock-control migration from the legacy
CLKC/MDLC provider to the SCMI Clock Protocol.

The legacy provider is not kept as a compatibility fallback. A clock consumer
must be migrated before it can build and run with the SCMI-based R-Car Gen5
configuration.

Clock control requests are now sent to the System Control Processor (SCP)
through the SCMI Clock Protocol. Clock consumers must reference the
`scmi_clk` provider and use an R8A78000 SCMI clock ID instead of a legacy
CLKC/MDLC clock specifier.

### Devicetree Migration

Replace the legacy clock provider and specifier in the consumer node. For
example:

```devicetree
/* Before: legacy CLKC/MDLC provider */
clocks = <&clkc CLKC_MOD R8A78000_MOD_I2C5>;
```

```devicetree
/* After: SCMI Clock Protocol provider */
clocks = <&scmi_clk R8A78000_SCMI_CLK_I2C5>;
```

Update the consumer's `clock-names` and its binding if the consumer needs
multiple clock supplies.

### Application Migration

Applications that only use a peripheral normally need no source change after
the board DTS has been migrated. An application that directly controls an
R-Car clock, however, must migrate its clock descriptor and configuration.

Enable the SCMI transport and clock provider when the board configuration does
not already select them:

```conf
CONFIG_ARM_SCMI=y
CONFIG_CLOCK_CONTROL_ARM_SCMI=y
```

Include `zephyr/drivers/clock_control/renesas_cpg_mssr.h` and use its neutral
`rcar_clk_t`, `RCAR_DT_CLOCKS_CELL_BY_IDX()`, and `RCAR_CLOCK_SUBSYS()`
helpers. They hide the representation difference between the legacy and SCMI
providers:

| Configuration | `rcar_clk_t` representation | Clock Control subsystem argument |
| --- | --- | --- |
| Legacy CLKC/MDLC | `struct rcar_cpg_clk` with `domain`, `module`, and `rate` fields | Pointer to the descriptor |
| SCMI Clock Control | `struct rcar_scmi_clk` with a `clock_control_subsys_t clk` SCMI ID | Encoded SCMI ID |

For portable application code, obtain the descriptor from DTS instead of
initializing `domain` or `module` directly, for example:

```c
static const rcar_clk_t uart_mod_clk =
	RCAR_DT_CLOCKS_CELL_BY_IDX(UART_NODE, 0);

const struct device *clk_dev = DEVICE_DT_GET(DT_CLOCKS_CTLR_BY_IDX(UART_NODE, 0));

ret = clock_control_on(clk_dev, RCAR_CLOCK_SUBSYS(uart_mod_clk));
```

Applications and out-of-tree drivers using only generic `clock_control_on()` and
`clock_control_off()` normally retain those calls after their DTS clock is
migrated. Code which includes `renesas_clkc_mdlc.h` or directly depends on
CLKC/MDLC-specific data must instead use the generic Clock Control API and the
devicetree clock specifier accepted by the SCMI provider.

Check every direct Clock Control API use individually:

* `clock_control_get_rate()` is not supported for the MDIO module.
* `clock_control_set_rate()`, `clock_control_async_on()`, and
  `clock_control_configure()` are not supported.

The application or driver must handle `-ENOTSUP` for an operation which the
selected clock does not implement. A rate required only as a known reference
can instead be represented by an appropriate fixed-rate clock in DTS when the
hardware design permits it.

> **Note:** SCMI Clock Protocol enables or disables a clock; it does not
> automatically release a separate SCMI reset domain. Before adding reset
> operations, check the HWUM and SCP reset table for the module's boot state,
> required transition sequence, reset-domain ownership, and whether the clock
> resource is the module itself or only a source/bus supply. If the module
> boots in standby or reset and must be brought to RUN, declare the
> corresponding `resets` property. Enable its required clock first, then call
> `reset_line_deassert()` before accessing module registers.

### Verification

Run the R-Car SCMI Clock Control test suite:

```sh
west build -p always -b rcar_ironhide_x5h/r8a78000/r52 \
  tests/drivers/firmware/scmi/renesas/rcar/clock
```

Then run a smoke test for the migrated peripheral. The SCMI clock test proves
protocol access; it does not prove that a peripheral has the complete clock configuration required
by that peripheral.

# Samples

Refer to the [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] section in the sidebar for instructions on executing the samples.

# Limitations

## Software

| No# | Zephyr Driver | Known Limitation |
| --- | ------------- | ---------------- |
| 1 | I2C | DMA-based transfers are not supported. All I2C transactions are performed using CPU-driven transfer mode. |
| 2 | DMA | Peripheral transfer modes on RT-DMAC and SCP-DMAC are not fully supported.|
| 3 | Interrupt Controller | Dynamic and direct interrupt handling have not yet been tested, only static interrupt handling has been verified. |
| 4 | UART | Asynchronous APIs (DMA-based transfer) are not supported. |
| 5 | Clock Control | `clock_control_get_rate()` is not supported for the MDIO module. `clock_control_set_rate()`, `clock_control_async_on()`, and `clock_control_configure()` are not supported. |
| 6 | Ethernet | AVB/TSN features are not supported, Qav/CBS traffic shaping, VLAN PCP-based priority handling, scheduled traffic, AVTP/AVB support, and frame preemption. |
| 7 | Ethernet | A hardware resource conflict may occur when Zephyr and U-Boot/Linux access the Ethernet hardware resources. To address this issue, the required patches for U-Boot and Linux are provided with this Zephyr release. Please contact us for this required patches.|
| 8 | MP-PHY | Only MP-PHY configuration for Ethernet is supported, other functions such as PCIe and USB are not supported. |
| 9 | Power Management (Power Domain) | Currently, only `pm_device_action_run()` supports `PM_DEVICE_ACTION_RESUME` and `PM_DEVICE_ACTION_SUSPEND` requests. Other APIs are not supported. |
| 10 | Power Management (System Power) | Currently, only `sys_reboot()` is supported, and it only handles `SYS_REBOOT_COLD`. `SYS_REBOOT_WARM` is not supported. |
| 11 | Reset Controller | The generic `reset_status()` API is not supported. Use the Renesas-specific `scmi_renesas_reset_status_get()` API instead. |
| 12 | MBOX | Only RT-RT and RT-SCP communication is supported in this release. RT-AP communication is not yet supported. |
| 13 | Counter | `counter_reset()` and `counter_set_value()` are not supported. <br> 64-bit tick APIs (`CONFIG_COUNTER_64BITS_TICKS`) are not supported: `counter_get_value_64()`, `counter_set_value_64()`, `counter_set_top_value_64()`, `counter_get_top_value_64()`, `counter_set_channel_alarm_64()`, `counter_set_guard_period_64()` and `counter_get_guard_period_64()`. |

## Hardware

| No# | Zephyr Driver | Known Limitation |
| --- | ------------- | ---------------- |
| 1 | DMA | Cyclic transfer mode is not supported. Only Normal transfer modes are available.|
| 2 | Clock Control | The `clock_control_async_on()` API is not supported, as it requires a hardware feature that is not currently available.|
| 3 | Audio Subsystem | Only half-duplex communication is supported, which is the minimum required to support the AK4619 codec on the X5H board (only one (SD) data line is available). <br> Only the SSI05 channel is supported, to match the current AK4619 support on the X5H board. <br> The 44.1 kHz sample rate cannot be tested, since the board uses a 24.576 MHz crystal. <br> The Ironhide X5H board lacks a DC bias circuit on the CN39 microphone input. Therefore, recording requires a self-powered microphone or a connection to audio line-out port of PC.|
| 4 | Watchdog | The Window Watchdog Timer (WWDT) cannot be stopped or reconfigured by software after the first trigger write. It only returns to the stopped state after reset release.|
| 5 | Counter | Each OSTM channel has only one compare register (OSTMnCMP), so each Counter device has only one alarm channel.|

# Next Release

| Release version         | Release date     | Release Scope                                          |
| ----------------------- | ---------------- | ------------------------------------------------------ |
| Phase4                  | Dec 31 2026      |**Tentatively** <br> Add an update patch (plan by Nov/Mid) to support Audio (SCU/DMACpp) for Volume Control and Sampling Rate changes <br> Support new Device Drivers: Error Control (ECM), SMMU, Watchdog (SWDT), CRC (WCRC), UCIe, PWM (TAUD), Virtio, TCM, TMU <br> Enhance the Ethernet (RSW3) driver to support the Audio use case.|


[wip_rcarsoc branch]: <https://github.com/renesas/zephyr/tree/wip_rcarsoc>
[wip_rcarsoc HAL branch]: <https://github.com/renesas/hal_renesas/tree/wip_rcarsoc>
[R-Car X5H Ironhide HW connection link]: <https://github.com/renesas/zephyr/wiki/R‐Car-X5H-Ironhide-Sample-and-Demo-hardware-configuration>

[GPIO]: <https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html>
[UART]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[SPI]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[I2C]: <https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html>
[PWM]: <https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html>
[Counter]: <https://docs.zephyrproject.org/latest/hardware/peripherals/counter.html>
[ADC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/adc.html>
[Flash]: <https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html>
[System Timer]: <https://docs.zephyrproject.org/latest/doxygen/html/group__clock__apis.html>
[Clock Control]: <https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html>
[SCMI Clock Control]: <https://docs.zephyrproject.org/latest/doxygen/html/group__scmi__clk.html>
[SCMI Reset Domain]: <https://docs.zephyrproject.org/latest/doxygen/html/group__scmi__reset.html>
[Reset Controller]: <https://docs.zephyrproject.org/latest/hardware/peripherals/reset.html>
[Power Domain]: <https://docs.zephyrproject.org/latest/services/pm/power_domain.html>
[System Power]: <https://docs.zephyrproject.org/latest/services/pm/system.html>
[ARM SCMI]: <https://docs.zephyrproject.org/latest/hardware/firmware/arm-scmi.html>
[DMA]: <https://docs.zephyrproject.org/latest/hardware/peripherals/dma.html>
[CAN]: <https://docs.zephyrproject.org/latest/hardware/peripherals/can/index.html>
[Pinctrl]: <https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html>
[MBOX]: <https://docs.zephyrproject.org/latest/hardware/peripherals/mbox.html>
[Ethernet]: <https://docs.zephyrproject.org/latest/connectivity/networking/api/ethernet.html>
[ETH-PHY]: <https://docs.zephyrproject.org/latest/doxygen/html/group__ethernet__phy.html>
[USB]: <https://docs.zephyrproject.org/latest/connectivity/usb/index.html>
[I2S]: <https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html>
[CODEC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/audio/codec.html>
[MDIO]: <https://docs.zephyrproject.org/latest/hardware/peripherals/mdio.html>
[RTC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/rtc.html>
[Watchdog]: <https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html>
[RPMsg (OpenAMP)]: <https://openamp.readthedocs.io/en/latest/index.html>
[PTP Clock]: <https://docs.zephyrproject.org/latest/doxygen/html/group__ptp__clock__interface.html>
[Beta1 Release]: <https://github.com/renesas/zephyr/tree/wip_rcarsoc_20260810>
[Beta2 Release]: <https://github.com/renesas/zephyr/tree/wip_rcarsoc_20261030>

[Upstream]: <https://github.com/zephyrproject-rtos/zephyr>