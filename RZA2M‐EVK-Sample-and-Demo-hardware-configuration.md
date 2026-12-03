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

>Note: only available on wip_rz branch

Connect **CN15 (LCD)** on the RZ/A2M EVK board to **CN32 (TFT Header)** on the RSK TFT Application Board (RSK+RZA1H RSK TFT Application Board Application Note)

**Pixel format**

- **Input format**: framebuffer format, configured by the `input-pixel-format` DT property. See the *Input format* column below.
- **Output format**: always XRGB8888, configured by the `pixel-format` DT property as `PANEL_PIXEL_FORMAT_XRGB_8888`, defined in `zephyr/include/zephyr/dt-bindings/display/panel.h`.

<table>
<thead>
<tr><th>Sample/Test</th><th>Input format<br>(<code>input-pixel-format</code>)</th><th>Build command</th></tr>
</thead>
<tbody>
<tr><td rowspan="3"><code>samples/drivers/display</code></td><td>RGB565</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/drivers/display -- -DCONFIG_TEST=y</code></pre></td></tr>
<tr><td>CLUT1</td><td><pre><code>west build -p always -b rza2m_evk samples/drivers/display -- \
  -DSHIELD=renesas_rsk_tft \
  -DCONFIG_TEST=y \
  -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_clut1.overlay</code></pre></td></tr>
<tr><td>RGB888</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/drivers/display -- \
  -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_xrgb8888.overlay</code></pre></td></tr>
<tr><td rowspan="2"><code>samples/subsys/display/color_palette</code></td><td>CLUT4</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/subsys/display/color_palette</code></pre></td></tr>
<tr><td>CLUT8</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/subsys/display/color_palette -- \
  -DCONFIG_DISPLAY_COLOR_PALETTE_MAX_SIZE=256 \
  -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_clut8.overlay</code></pre></td></tr>
<tr><td rowspan="6"><code>tests/drivers/display/display_read_write</code></td><td>RGB565</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write</code></pre></td></tr>
<tr><td>CLUT1</td><td><pre><code>west build -p always -b rza2m_evk tests/drivers/display/display_read_write -- \
  -DSHIELD=renesas_rsk_tft \
  -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/drivers/display/boards/rza2m_evk_clut1.overlay</code></pre></td></tr>
<tr><td>CLUT4</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- \
  -DCONFIG_DISPLAY_COLOR_PALETTE=y \
  -DCONFIG_DISPLAY_COLOR_PALETTE_MAX_SIZE=16 \
  -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/subsys/display/color_palette/boards/rza2m_evk.overlay</code></pre></td></tr>
<tr><td>CLUT8</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- \
  -DCONFIG_DISPLAY_COLOR_PALETTE=y \
  -DCONFIG_DISPLAY_COLOR_PALETTE_MAX_SIZE=256 \
  -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/subsys/display/color_palette/boards/rza2m_evk_clut8.overlay</code></pre></td></tr>
<tr><td>YCbCr422</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- \
  -DEXTRA_DTC_OVERLAY_FILE=boards/rza2m_evk_yuyv.overlay</code></pre></td></tr>
<tr><td>RGB888</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft tests/drivers/display/display_read_write -- \
  -DEXTRA_DTC_OVERLAY_FILE=../../../../samples/drivers/display/boards/rza2m_evk_xrgb8888.overlay</code></pre></td></tr>
<tr><td rowspan="2"><code>samples/modules/lvgl/demos</code></td><td>RGB565 (Benchmark)</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/modules/lvgl/demos -- \
  -DCONFIG_LV_Z_DEMO_BENCHMARK=y \
  -DCONFIG_LV_Z_MEM_POOL_SIZE=131072</code></pre></td></tr>
<tr><td>RGB565 (Widgets)</td><td><pre><code>west build -p always -b rza2m_evk --shield renesas_rsk_tft samples/modules/lvgl/demos -- \
  -DCONFIG_LV_Z_DEMO_WIDGETS=y \
  -DCONFIG_LV_Z_MEM_POOL_SIZE=131072</code></pre></td></tr>
</tbody>
</table>
