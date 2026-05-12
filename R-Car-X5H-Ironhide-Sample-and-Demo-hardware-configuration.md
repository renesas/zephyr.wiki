Followings are hardware connection and test samples for the R-Car X5H Ironhide board.

## Default UART connection

| Physical Interface        | Location    | Software Interface       | Converter | Further Information|
| --------- | ----------------- | ---------------------------------- |-----------|--------------------|
| CN44_USB_PORT  | CPU Board             | SCIF1/HSCIF0           | FT2232H-56Q  | Default Zephyr serial on SCIF1/ Linux serial on HSCIF0|

## Hardware connection for UART samples

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/drivers/uart/echo_bot`

* zTest uart_basic_api (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: refer to [default UART connection](#default-uart-connection).
   * Build command:
       * `west build -p always -b rcar_ironhide_x5h/r8a7800/r52 tests/drivers/uart/uart_basic_api`

## Hardware connection for GPIO samples

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/basic/blinky`

* [Button](https://docs.zephyrproject.org/latest/samples/basic/button/README.html) (samples/basic/button): Simple button test
    * HW configuration: refer to [default UART connection](#default-uart-connection).
    * Build command: `$ west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/basic/button`
