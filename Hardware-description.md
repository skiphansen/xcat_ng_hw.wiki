# Hardware description

The next generation Xcat interface will be based on the Raspberry Pi Pico board.
The RP2040 chip has 30 GPIOs, but only 26 are usable on the Pico board.

The legacy Xcat was based on the 16F874 pic which provided 35 GPIO lines.  

Because fewer GPIO pins are available the next generation Xcat can not support all of the possible
functions supported by the legacy Xcat.

## Xcat TNG limitations vrs legacy Xcat.

1. Doug Hall user function output UF4 to UF7 are not implemented.
2. The digital pot connections are shared with COS monitoring and transmitter power selection.
3. The optional +2.5Khz output is not supported.


## Syntor X signal usage
| Signal | # bits | Direction from<br>the Xcat's perspective||
|-|-|-| -|
| Data bus | 8 | out | EEPROM Data out |
| Address bus | 10 | in | EEPROM Address in (1k bytes) |
| Txd | 1 | out | CI-V transmit data from Xcat|
| Rxd | 1 | in | CI-V receive data to Xcat |
| Mode6 | 1 | out | Mode6 out from Xcat to Syntor |
| COS | 1 | in | COS from Syntor to Xcat<br>(Or /CE as a fallback in case we need it) |
| Sync Clock | 1| in |Doug Hall interface clock |
| Sync Data | 1 | in | Doug Hall interface data |
| I2C SDA | 1 | in/out | I2C expansion |
| I2C SCL | 1 | in/out | I2C expansion |
| total | 26||

## I2C expansion

The I2C expansion bus can OPTIONALLY be used to provide
- Digital pot support for squelch or volume
- GPIO expansion for high/low TX power selection
- GPIO expansion for Doug Hall user function outputs
- Things we haven't thought about yet! 

## Raspberry Pi Pico pin assignments

| Signal | Function | Pin |
| - | - | - |
| Txd | UART0 Tx | 1 |
| Rxd | UART0 Rx | 2 |
| I2C SDA | I2C1 SDA | 4 |
| I2C SCL | I2C1 SCL | 5 |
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
| Sync Clock | GP22  | 29 |
| Sync Data | GP26 | 31 |
| Mode6 | GP27  | 32 |
| COS | GP28  | 34 |

## Xcat NG accessory cable pin assignments

| Signal | Pin | ||
| - | -| -|-|
| GND| 1,2 |||
| I2C SDA | 3 | in/out | Optional for digital pots<br>**or** Doug Hall UF outputs<br>**or** ??? |
| I2C SCL | 4 | in/out | Optional for digital pots<br>**or** Doug Hall UF outputs<br>**or** ??? |
| CI-V_Tx | 5 | out | CI-V data from Xcat (see note 1)|
| CI-V_Rx | 6 | in | CI-V data to Xcat (see note 1)|
| Mode6 | 7| out | Xcat to Syntor Mode 6 |
| COS | 8 | in | Syntor carrier detect |
| DH Clock | 9 | in | Doug Hall Clock to Xcat |
| DH Data | 10 | in | Doug Hall Data to Xcat |
| +5V | 11,12 |||

Notes:
1. For a single wire Ci-V interface connect CI-V_Tx and CI-V_Rx together.

## Legacy Xcat features are not supported on the Xcat 9000

1. CI-V (replaced by SB9600)
2. Doug Hall interface.
3. Digital squelch pot.
4. +2.5Khz channel step
5. High / low Tx power selection.

## Syntor X9000 signal usage
| Signal | # bits | Direction from<br>the Xcat's perspective||
|-|-|-| -|
| Data bus | 8 | out | EEPROM Data out |
| Address bus | 13 | in | EEPROM Address in (8k bytes) |
| Txd | 1 | out | SB9600 transmit data from Xcat|
| Rxd | 1 | in | SB9600 receive data to Xcat |
| Busy | 1 | in | SB9600 Busy input from X9000 to Xcat |
| Busy | 1| out | SB9600 Busy output from Xcat to open collector driver to SB9600 Busy line |
| spare | 1 | ? | ? |
| total | 26||
