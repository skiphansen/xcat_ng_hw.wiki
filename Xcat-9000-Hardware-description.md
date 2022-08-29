## Syntor X9000 signal usage
| Signal | # bits | Direction from<br>the Xcat's perspective||
|-|-|-| -|
| Address/Data bus | 8 | in/out | EEPROM Address lines A0-A7, Data D0-D7 |
| Address bus | 5 | in | EEPROM Address lines A8 - A12 (max 8k bytes) |
| Txd0 | 1 | out | CI-V transmit data from Xcat|
| Rxd0 | 1 | in | CI-V receive data to Xcat |
| COS | 1 | in | COS from Syntor to Xcat |
| Sync Clock | 1| in |Doug Hall interface clock |
| Sync Data | 1 | in | Doug Hall interface data |
| I2C SDA | 1 | in/out | I2C expansion |
| I2C SCL | 1 | in/out | I2C expansion |
| Txd1 | 1 | out | SB9600 transmit data from Xcat|
| Rxd1 | 1 | in | SB9600 receive data to Xcat |
| Busy in | 1 | in | SB9600 Busy input from X9000 to Xcat |
| Busy out | 1| out | SB9600 Busy output from Xcat to open collector driver to SB9600 Busy line |
| PlugRd | 1 | in | EEPROM /OE and /CE active |
| BufDirIn | 1 | out | Processor drives low when Syntor is reading the code plug |
| total | 26||

## Raspberry Pi Pico pin assignments

| Signal | Function | Pin |
| - | - | - |
| Txd | UART0 Tx | 1 |
| Rxd | UART0 Rx | 2 |
| SDA | I2C1_SDA | 4 |
| SCL | I2C1_SCL | 5 |
| CI_Tx | UART1 TX  | 6 |
| CI_Rx | UART1 RX  | 7 |
| BusyOut | GP6  | 9 |
| BusyIn | GP7  | 10 |
| db0 | GP8  | 11 |
| db1 | GP9  | 12 |
| db2 | GP10  | 14 |
| db3 | GP11  | 15 |
| db4 | GP12  | 16 |
| db5 | GP13  | 17 |
| db6 | GP14  | 19 |
| db7 | GP15  | 20 |
| A8 | GP16  | 21 |
| A9 | GP17  | 22 |
| A10 | GP18  | 24 |
| A11 | GP19  | 25 |
| A12 | GP20  | 26 |
| dh_clk_in | GP21  | 27 |
| dh_data_in | GP22  | 29 |
| COS_in | GP26 | 31 |
| PlugRd | GP27  | 32 |
| BufDirIn | GP28  | 34 |

## Xcat 9000 accessory cable pin assignments

| Signal | Pin | ||
| - | -| -|-|
| Bus+ | 1 | in/out | SB9600 data bus |
| Bus- | 2 | in/out | SB9600 data bus |
| Busy  | 3 | out | SB9600 busy |
| CI-V rx | 4 | in |
| COS | 5 | in | COS from Syntor to Xcat |
| CI-V tx | 6 | out | CI-V |
| Sync Clock | 7| in |Doug Hall interface clock |
| I2C SDA | 8 | in/out | I2C expansion |
| Sync Data | 9 | in | Doug Hall interface data |
| I2C SCL | 10 | in/out | I2C expansion |
| GND| 11, 12 |||