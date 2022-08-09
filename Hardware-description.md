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
| Sync Clock | 1| in |Doug Hall interface clock |
| Sync Data | 1 | in | Doug Hall interface data |
| User function 1<br>**or**<br>COS in<br>**or**<br>Digital pot CS<br>**or**<br>PTT input| 1 | in<br>**or**<br>out |Doug Hall UF1<br>**or**<br>Carrier sense from Syntor to Xcat<br>**or**<br>Squelch pot CS from Xcat to digital pot<br>**or**<br>PTT input to Xcat (Palomar controller) |
| User function 2<br>**or**<br>low power select<br>**or**<br>Digital pot clock | 1 | out |Doug Hall UF2<br>**or**<br>Low power select from Xcat to radio<br>**or**<br>Squelch pot clock from Xcat to digital pot |
| User Function 3<br>**or**<br>high power select<br>**or**<br>Digital pot Data | 1 | out |Doug Hall UF3<br>**or**<br>HIgh power select from Xcat to radio<br>**or**<br>Squelch pot data from Xcat to digital pot |
| total | 26||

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


