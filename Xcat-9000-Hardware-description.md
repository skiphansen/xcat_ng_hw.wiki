## Syntor X9000 signal usage
| Signal | # bits | Direction from<br>the Xcat's perspective||
|-|-|-| -|
| Data bus | 8 | out | EEPROM Data out |
| Address bus | 13 | in | EEPROM Address in (8k bytes) |
| Txd | 1 | out | SB9600 transmit data from Xcat|
| Rxd | 1 | in | SB9600 receive data to Xcat |
| Busy in | 1 | in | SB9600 Busy input from X9000 to Xcat |
| Busy out | 1| out | SB9600 Busy output from Xcat to open collector driver to SB9600 Busy line |
| spare | 1 | ? | ? |
| total | 26||

## Raspberry Pi Pico pin assignments

| Signal | Function | Pin |
| - | - | - |
| Txd | UART0 Tx | 1 |
| Rxd | UART0 Rx | 2 |
| Busy In | GP2 | 4 |
| Busy Out | Gp3 | 5 |
| D0 | GP4  | 6 |
| D1 | GP5  | 7 |
| D2 | GP6  | 9 |
| D3 | GP7  | 10 |
| D4 | GP8  | 11 |
| D5 | GP9  | 12 |
| D6 | GP10  | 14 |
| D7 | GP11  | 15 |
| A0 | GP12  | 16 |
| A1 | GP13  | 17 |
| A2 | GP14  | 19 |
| A3 | GP15  | 20 |
| A4 | GP16  | 21 |
| A5 | GP17  | 22 |
| A6 | GP18  | 24 |
| A7 | GP19  | 25 |
| A8 | GP20  | 26 |
| A9 | GP21  | 27 |
| A10 | GP22  | 29 |
| A11 | GP26 | 31 |
| A12 | GP27  | 32 |
| spare | GP28  | 34 |

## Xcat 9000 accessory cable pin assignments

| Signal | Pin | ||
| - | -| -|-|
| GND| 1,2 |||
| Bus+ | 3 | in/out | SB960 data bus |
| Bus- | 4 | in/out | SB960 data bus |
| Busy  | 5 | out | SB960 busy |
| n/c | 6 | ||
| +5V | 7,8 |||

## Legacy Xcat features are not supported on the Xcat 9000

1. CI-V (replaced by SB9600)
2. Doug Hall interface.
3. Digital squelch pot.
4. +2.5Khz channel step
5. High / low Tx power selection.