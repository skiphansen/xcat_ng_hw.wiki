## Hardware description

The next generation Xcat interface will be based on the Raspberry Pi Pico board.
The PIO has 26 usable GPIO lines.

## Syntor X signal usage
| Signal | bits | |
|-|-|-|
| Data bus | 8 | EEPROM Data out |
| Address bus | 10 | EEPROM Address in (1k bytes) |
| Txd | 1 | CI-V transmit data |
| Rxd | 1 | CI-V receive data |
| Sync Clock | 1 | Doug Hall interface clock |
| Sync Data | 1 | Doug Hall interface data |
| COS in | 1 | Carrier sense from Syntor to Xcat |
| Mode6 | 1 | Mode6 out from Scat to Syntor |

Total GPIOs used: 24 (2 spare)
