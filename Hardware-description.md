## Hardware description

The next generation Xcat interface will be based on the Raspberry Pi Pico board.
The RP2040 chip has 30 GPIOs, but only 26 are usable on the Pico board.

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
| COS in<br>or<br>Digital port CS| 1 | in<br>or<br>out |Carrier sense from Syntor to Xcat<br>or<br>Squelch pot CS from Xcat to digital pot |
| User function 1<br>or<br>low power select<br>or<br>Digital pot clock | 1 | out |Doug Hall UF1<br>or<br>Low power select from Xcat to radio<br>or<br>Squelch pot clock from Xcat to digital pot |
| User Function 2<br>or<br>high power select<br>or<br>Digial pot Data | 1 | out |Doug Hall UF2<br>or<br>HIgh power select from Xcat to radio<br>or<br>Squelch pot data from Xcat to digital pot |
| total | 26||
