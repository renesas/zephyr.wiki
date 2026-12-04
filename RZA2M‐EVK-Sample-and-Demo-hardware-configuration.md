Followings are hardware connection and test samples for RZ/A2M-EVK, for more detail on 1st setup hardware connection, please visit [RZ/A2M Group User's Manual: Hardware](https://www.renesas.com/en/document/mah/rza2m-group-users-manual-hardware) and [Getting Started with the Renesas RZ/A2M Evaluation Board Kit ( R01QS0038EJ0103 )](https://www.renesas.com/en/document/qsg/getting-started-renesas-rza2m-evaluation-board-kit-r01qs0038ej0103)

**Default HW configuration**

* CPU Board:

| HW        | Configurations    | Remark                             |
| --------- | ----------------- | ---------------------------------- |
| SW1[1:8]    | OFF, ON, OFF, ON, ON, OFF, OFF, OFF | Functions of System Setting DIP Switch|

* Sub Board:

| HW        | Configurations    | Remark                             |
| --------- | ----------------- | ---------------------------------- |
| SW1 | ON | Power supply switch |
| SW6[1:10] | ON, ON, ON, OFF, OFF, OFF, OFF, ON, ON, ON | DIP Switch Functions |

The UART port is accessed by USB-Serial port (CN5).

## **Hardware connection for UART samples**

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rza2m_evk samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rza2m_evk tests/drivers/uart/uart_basic_api`

## **Hardware connection for GPIO samples**

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky

   * HW configuration: No additional connection.
   * Build command: `west build -p always -b rza2m_evk samples/basic/blinky`

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b rza2m_evk tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration:

       * Wire pin PG_2 (CN17- 24) to pin PG_0 (CN17- 26)

   * Build command: `west build -p always -b rza2m_evk tests/drivers/gpio/gpio_basic_api`

## **Hardware connection for Display and LVGL**

> Note: only available on wip_rz branch

Connect **CN15 (LCD)** on the RZ/A2M EVK board to **CN32 (TFT Header)** on the RSK TFT Application Board (*RSK+RZA1H RSK TFT Application Board Application Note*).

**Pixel format**

- **Input format**: framebuffer format, configured by the `input-pixel-format` DT property. See the *Input format* column below.
- **Output format**: always RGB888, configured by the `pixel-format` DT property as `PANEL_PIXEL_FORMAT_RGB_888`, defined in `zephyr/include/zephyr/dt-bindings/display/panel.h`.

> **Note:** Input format `PIXEL_FORMAT_XRGB_8888` matches the framebuffer size and memory for RGB888 defined in the HUM (Figure 38.4, page 2677): the RGB888 layout is `8'h00 | R[7:0] | G[7:0] | B[7:0]`, which corresponds to 4 bytes per pixel. If `PIXEL_FORMAT_RGB_888` were used, the software would calculate 3 bytes per pixel while the VDC6 hardware reads 4 bytes per pixel, resulting in pixel data misalignment and incorrect colors.

| Sample/Test | Input format (`input-pixel-format`) | Build command |
|---|---|---|
| `samples/drivers/display` | RGB565 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/drivers/display -- -DCONFIG_TEST=y` |
| | CLUT1 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/drivers/display -- -DCONFIG_TEST=y -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_clut1.overlay` |
| | RGB888 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/drivers/display -- -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_xrgb8888.overlay` |
| `samples/subsys/display/color_palette` | CLUT4 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/subsys/display/color_palette` |
| | CLUT8 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/subsys/display/color_palette -- -DCONFIG_DISPLAY_COLOR_PALETTE_MAX_SIZE=256 -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_clut8.overlay` |
| `tests/drivers/display/display_read_write` | RGB565 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write` |
| | CLUT1 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/drivers/display/boards/rza2m_evk_clut1.overlay` |
| | CLUT4 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- -DCONFIG_DISPLAY_COLOR_PALETTE=y -DCONFIG_DISPLAY_COLOR_PALETTE_MAX_SIZE=16 -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/subsys/display/color_palette/boards/rza2m_evk.overlay` |
| | CLUT8 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- -DCONFIG_DISPLAY_COLOR_PALETTE=y -DCONFIG_DISPLAY_COLOR_PALETTE_MAX_SIZE=256 -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/subsys/display/color_palette/boards/rza2m_evk_clut8.overlay` |
| | YCbCr422 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_yuyv.overlay` |
| | RGB888 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/drivers/display/boards/rza2m_evk_xrgb8888.overlay` |
| `samples/modules/lvgl/demos` | RGB565 (Benchmark)(*) | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/modules/lvgl/demos -- -DCONFIG_LV_Z_DEMO_BENCHMARK=y` |
| | RGB565 (Widgets) | `west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/modules/lvgl/demos -- -DCONFIG_LV_Z_DEMO_WIDGETS=y` |

**(*) LVGL benchmark result**

LVGL 9.6.0 benchmark on Zephyr (`samples/modules/lvgl/demos` with `-DCONFIG_LV_Z_DEMO_BENCHMARK=y`, input format RGB565, output format RGB888). Times are in ms.

| Scene | Avg. CPU | Avg. FPS | Avg. time | Render time | Flush time |
|---|---|---|---|---|---|
| Empty screen | 19% | 29 | 13 | 1 | 12 |
| Moving wallpaper | 26% | 29 | 16 | 4 | 12 |
| Single rectangle | 3% | 29 | 8 | 0 | 8 |
| Multiple rectangles | 23% | 29 | 16 | 1 | 15 |
| Multiple RGB images | 15% | 29 | 12 | 1 | 11 |
| Multiple ARGB images | 20% | 29 | 13 | 3 | 10 |
| Rotated ARGB images | 29% | 29 | 18 | 7 | 11 |
| Multiple labels | 33% | 29 | 18 | 5 | 13 |
| Screen sized text | 81% | 25 | 38 | 27 | 11 |
| Multiple arcs | 7% | 29 | 10 | 1 | 9 |
| Containers | 12% | 29 | 11 | 2 | 9 |
| Containers with overlay | 55% | 29 | 31 | 13 | 18 |
| Containers with opa | 16% | 29 | 13 | 4 | 9 |
| Containers with opa_layer | 27% | 29 | 16 | 7 | 9 |
| Containers with scrolling | 35% | 29 | 17 | 6 | 11 |
| Widgets demo | 56% | 29 | 26 | 14 | 12 |
| **All scenes avg.** | **28%** | **28** | **17** | **6** | **11** |

Notes from the log:

- FPS is capped at about 29-30 by the default 33 ms LVGL refresh period (`CONFIG_LV_DEF_REFR_PERIOD`).
- `LV_USE_CHECK_ARG` is enabled, which slows the widgets demo.
- `LV_DRAW_LAYER_SIMPLE_BUF_SIZE` is small, which makes `opa_layered` slow; LVGL suggests at least 1/20 of the screen (> 38 kB).

## **Thermostat app (`app/thermostat`)**

>Note: only available on wip_rz branch

LVGL thermostat demo (Elite skin) on the in-tree VDC6 driver: 800x480 panel and FT5x16 touch from the `renesas_rsk_tft` shield. Details are in `app/thermostat/README.md`.

| Configuration | Input format (`input-pixel-format`) | Build command |
|---|---|---|
| Double buffer (default) | RGB565 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft app/thermostat` |
| Zero copy | XRGB8888 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft app/thermostat -- -DEXTRA_CONF_FILE=xrgb8888.conf -DEXTRA_DTC_OVERLAY_FILE=xrgb8888.overlay` |
| Double buffer (not supported, RAM overflow) | XRGB8888 | `west build -p always -b rza2m_evk --shield renesas_rsk_tft app/thermostat -- -DEXTRA_DTC_OVERLAY_FILE=xrgb8888.overlay` |

Memory footprint (internal SRAM: 3968 KB):

| | RGB565 double buffer | XRGB8888 zero copy | XRGB8888 double buffer |
|---|---|---|---|
| Driver framebuffers | 2 × 750 KB (`CONFIG_RENESAS_RZA2M_VDC6_FB_DOUBLE=y`, default) | None (`CONFIG_RENESAS_RZA2M_VDC6_FB_ZERO_COPY=y`) | 2 × 1500 KB (`CONFIG_RENESAS_RZA2M_VDC6_FB_DOUBLE=y`, default) |
| LVGL buffers | 2 × 75 KB, partial refresh | 1 × 1.5 MB, direct rendering | 2 × 75 KB, partial refresh |
| RAM usage | 3404 KB (85.8%) | 3252 KB (82.0%) | About 4904 KB (123.6%): link fails, overflows by 936 KB |

