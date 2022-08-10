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
