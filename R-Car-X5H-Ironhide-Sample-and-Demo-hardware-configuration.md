Followings are hardware connection and test samples for the R-Car X5H Ironhide board.

## Default UART connection

| Physical Interface        | Location    | Software Interface       | Converter | Further Information|
| --------- | ----------------- | ---------------------------------- |-----------|--------------------|
| CN44_USB_PORT (USB 2.0 Micro-B) | CPU Board             | SCIF1/HSCIF0           | FT2232H-56Q  | Default Zephyr serial on SCIF1/ Linux serial on HSCIF0|

The default UART port can be accessed by connecting a USB 2.0 Micro-B cable to the **CN44_USB_PORT** on the board.

Open a serial terminal, such as Tera Term or minicom, with the following settings:

Speed: 115200
Data: 8 bits
Parity: None
Stop bits: 1

## Build and Flash Guideline

For required tool and environment setup to develop Zephyr, please check: [System Requirements](https://github.com/renesas/zephyr/wiki/Renesas-R-Car-Gen5-Zephyr-Support#system-requirements)

## 1. Build Command

```sh
west build -p always -b rcar_ironhide_x5h/r8a7800/r52 <application_path>
```

## 2. Flash Command

At this time, no direct flashing method is officially supported by this Zephyr port. However, it is possible to load the Zephyr binary via: [How to flash bootloaders to the Ironhide board ](https://rcar-env.pages.rcarenv.dgn.renesas.com/rcar-sdk-document/startup_guide/current/body.html#_silrfs2x_how_to_build_and_run_r_car_xos_sample_application) and replace `Test Bare metal RT` images with Zephyr images for corresponding cores.


## UART Sample

* [hello_world](https://docs.zephyrproject.org/latest/samples/hello_world/README.html)

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `$ west build -b rcar_ironhide_x5h/r8a7800/r52 -p always samples/hello_world`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/drivers/uart/echo_bot`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* zTest uart_basic_api (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a7800/r52 tests/drivers/uart/uart_basic_api`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

## GPIO Sample

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/basic/blinky`
   * Flash command: refer to [2. Flash Command](#2-flash-command).

* [Button](https://docs.zephyrproject.org/latest/samples/basic/button/README.html) (samples/basic/button): Simple button test
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/basic/button`
   * Flash command: refer to [2. Flash Command](#2-flash-command).
