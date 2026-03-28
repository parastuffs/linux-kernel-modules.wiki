You will be working with a board from [Citronics](https://citronics.eu/).
Information about the board still is under embargo for now, more details will come here later.

## Set the board in default mode

> [!IMPORTANT]
> There are two main modes: **Debug** and **Default**.
> We switch to default mode (regular boot into Linux) by moving the jumper next to the USB-C port to the left (`PWR`) **and** the big blue switch to the left as well (`DFLT`).
> We do so only when the board is powered down!

## UART connection
The board UART connections are located to the left of the battery holder. 

![board_uart](https://github.com/user-attachments/assets/18d38b37-7d08-4a54-94fc-c08de178f178)

The default configuration is as follows:

|Parameter 	|Value|
| --- | --- |
|Baud rate |	115200|
|Data bits 	|8|
|Parity 	|None|
|Stop bits 	|1|
|Hardware flow control 	|Disabled|
|Software flow control 	|Enabled|

> [!WARNING]
> Contrarily to the usual convention, we need to connect `TX` on board side to `TX` on converter side, and `RX` to `RX`.

## Default login
The default login:password pair is `citro:citro`.