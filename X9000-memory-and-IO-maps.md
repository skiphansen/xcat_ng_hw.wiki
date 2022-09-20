Details here have been worked out by members of the group.  The data is 
incomplete, and of course may contain errors.

# Memory Map

## Overview

| Start | End | Contents |
| --- | --- | --- |
| 0000 | 0027 | MPU control registers |
| 0028 | 003F | Nothing (what does MPU do with external address lines in this range?) |
| 0040 | 013F | MPU on-board RAM (what does MPU do with external address lines in this range?) |
| 0140 | 3FFF | Nothing |
| 4000 | 4007 | Write (only) synthesizer registers, latch U503 (makes strobe low) |
| 4008 | 400F | Write (only) synthesizer registers, latch U503 (makes strobe high) |
| 4010 | 7FFF | Alias of the synthesizer registers, i.e. not used |
| 8000 | 87FF | Code plug, 2k EEPROM |
|      | 9FFF | Code plug, 8k EEPROM |
|      | BFFF | Code plug, 16k EEPROM (radio contains provision for such a rom, maybe for 128 or 255 mode SP support?) |
| C000 | C000 | Write: Audio Control Bus, latch U504 |
| C000 | FFFF | Read: Firmware EPROM |

### Audio control bus bitmap

| Bit | Mask | Function |
| --- | --- | --- |
| 0 | 0x01 | Option RX through de-emphasis filter (inverted at switch) |
| 1 | 0x02 | Option RX flat (inverted) |
| 2 | 0x04 | Option TX through splatter filter (inverted) |
| 3 | 0x08 | Option TX flat |
| 4 | 0x10 | (Audio?) Preamp /WE (active low) |
| 5 | 0x20 | Squelch LSB (controls Q203) |
| 6 | 0x40 | Squelch MSB (controls Q202) |
| 7 | 0x80 | Mic Mute (inverted) |

## Port 2 bits

| Bit | Mask | | Function |
| --- | --- | --- | --- |
| 0 | 0x01 | in | Busy In |
| 1 | 0x02 | out | Busy Out |
| 2 | 0x04 | out | PL/DPL Filter Sel |
| 3 | 0x08 | in | Serial RX Data |
| 4 | 0x10 | out | (Serial?) TX Data |
| 5 | 0x20 | out | Preamp Clock |
| 6 | 0x40 | out? | Alert Tone |
| 7 | 0x80 | out | Preamp Data |

## Port 5 bits

| Bit | Mask | | Function |
| --- | --- | --- | --- |
| 0 | 0x01 | in | /Sync from synthesizer low at "appropriate time to send new programming information" 
| 1 | 0x02 | in | PTT |
| 2 | 0x04 | out | to CR515, CR516, JU505 (MPU P5-2/pin 19 is normally connect to J301/15 (Spare); in trunking applications, J301/15 is instead connected to MPU P6-2/pin 27 (PA Enable)) |
| 3 | 0x08 | in | Connected to VCC |
| 4 | 0x10 | in | /Test |
| 5 | 0x20 | in | Squelch decision |
| 6 | 0x40 | in | Channel activity |
| 7 | 0x80 | in | Detected PL |

## Port 6 bits

| Bit | Mask | Dir | Function |
| --- | --- | --- | --- |
| 0 | 0x01 | out | Audio /Mute |
| 1 | 0x02 | out | Detector /Mute |
| 2 | 0x04 | out | PA Enable<br>Note: PA enable is disabled in HW until the VCO locks. |
| 3 | 0x08 | out | Keyed 9.4 V Enable (antenna tx/rx relay control, preamp disable)<br>To transmit this pin and PA enable must both be set. |
| 4 | 0x10 | out | PL Bit 0 |
| 5 | 0x20 | out | PL Bit 1 |
| 6 | 0x40 | out | PL Bit 2 |
| 7 | 0x80 | out | PL Bit 3 |

## Code Plug layout

I have most of MDC-600 and some of MDC-1200 figured out, but ran out of time to edit tonight. /drb

| Start | Bytes | Bits | ShortName | Description |
| --- | --- | --- | --- | --- |
| 0x00 | 2 |       | Last Adr        | Offset of last byte in plug MSB, LSB  (observed: 2k: 07FF, 8k: 1FFF; presumably a 16k would be 0x3FFF) |
| 0x02 | 2 |       | Checksum        | Simple 16 bit checksum of plug contents of 16 bit words from 0004-end |
| ... |||||
| 0x07 | 1 |       | SB9600_Adr      | Radio's address on SB9600 bus (usually 1) |
| 0x08 | 1 |       | NumModes        | Number of active user modes |
| 0x09 | 1 |       | ModeTblEntryLen | The number of bytes in a single mode in the mode table -- this is 24 (0x18) in all known examples |
| 0x0A | 1 | b3-b0 | MinAlertVol     | Minimum alert volume level (prevents turning beeps down too far?) |
| 0x0B | 1 | b2-b0 | DefSquelch      | Default squelch setting, values 0-4 |
| ... |||||
| 0x0C | 1 | b3     | | |
| | | b2     | | |
| | | b1     | | |
| | | b0     | | |
| 0x0D | 1 |       | BandBM          | Bit mapped variable encoding the radio band (see below) |
| 0x0E | 1 |       | HomeMode        | Home mode |
| 0x0f | 1 |       | TotalModes      | Number user modes + number of option modes|
| ... |||||
| 0x14 | 2 |       |                 | Usually 0xC020 |
| ... |||||
| 0x18 | 2 |       | MPLDataPtr      | Offset in code plug where PL/MPL table begins -- observed to be 0700 in 2k, 1E00 in 8k plugs |
| ... |||||
| 0x1A | 1 |       | InitMode        | Number of the mode selected by the radio at startup; if 0, radio uses 1 |
| 0x1B | 1 |       | NumMPLs         | Number of MPLs active in the code plug |
| ... |||||
| 0x40 | 1 | b7    |                 | Siren/PA is attached? |
|      |   | b6    |                 | ... |
|      |   | b5    |                 | 1=manual siren tone airhorn |
|      |   | b4    |                 | 1=manual siren tone yelp |
|      |   | b3    |                 | 1=manual siren tone wail |
|      |   | b2    |                 | 1=ignition sense for public address on; 0=off |
|      |   | b1    |                 | 1=ignition sense for external radio on; 0=off |
|      |   | b0    |                 | 1=ignition sense for siren on; 0=off |
| 0x41 | 1 | b7    |                 | Siren/PA type? 1=Option W589 (PA only); 0=Option W269 (Siren/PA) |
|      |   | b6    |                 | 1=siren option audio routing off; 0=on |
|      |   | b5    |                 | 1=hilo/airhorn siren tones off; 0=on |
|      |   | b4    |                 | 1=siren powers up reset on; 0=off |
|      |   | b3-b0 |                 | default pa volume level |
| ... |||||
| 0x68 | 1 | b7    |                 | Voice storage (W712) PTT ID enabled |
|      |   | b6    |                 ||
|      |   | b5    |                 | 1=do ptt id/emergency alert at beginning |
|      |   | b4    |                 | 1=do ptt id/emergency alert at beginning |
|      |   | b3-b0 |                 | ptt id/emergency - system delay, hundreds of ms, 0-15 |
| 0x69 | 1 | b7    |                 | ptt id/emergency - 1=use specified mode for ptt id |
|      |   | b6    |                 | 1=mode slaved ptt id |
|      |   | b5    |                 | 1=disable ptt id sidetone |
|      |   | b4    |                 | 1=silent alarm enabled |
|      |   | b3    |                 ||
|      |   | b2    |                 ||
|      |   | b1    |                 ||
|      |   | b0    |                 ||
| ... |||||
| 0x6B | 1 |       | PTTidMode       | Use mode for ptt id / emergency alert, or current mode if 0 |
| 0x6C | 1 |       | PTTidSysNo      | System number for ptt id / emergency alert |
| 0x6D | 1 |       | PTTidGroupNo    | Group number for ptt id / emergency alert |
| 0x6E | 2 |       | PTTidUnitID     | Unit ID for ptt id / emergency alert |
| ... |||||
| 0x70 | 1 |       |                 | DTMF unit bits |
|      |   | b5    |                 | 1=horn and lights enabled |
|      |   | b4    |                 ||
|      |   | b3    |                 | 1=keypad disabled |
| 0x71 | 1 |       |                 | DTMF decoder muting group, two BCD digits, but digit 0 is replaced by 'b'<br>i.e. 00=>bb, 10=>1b, etc |
| 0x72 | 2 |       |                 | DTMF decoder - unit id, as four BCD digits |
| 0x74 | 1 | b7-b4 |                 | DTMF auto connect code<br>digits 1-9 represent themselves, a=*, b=0, c=# |
| ... |||||
| 0x76 | 1 | b3-b0 |                 | DTMF digit / interdigit time<br>60 to 360 ms in steps of 20ms, 0=60, f=360 |
| 0x77 | 1 | b1    |                 | DTMF unit - global mode slaved telephone on |
|      |   | b2    |                 | DTMF unit - global mode slaved DTMF unit call on |
| 0x78 | 1 | b3    |                 | DTMF decoder - 1=no muting |
|      |   | b2    |                 | DTMF decoder - 1=DTMF unit call encode and decode on |
|      |   | b1    |                 ||
|      |   | b0    |                 | DTMF decoder - 1=telephone interconnect encode on |
| 0x79 | 1 | b7-b4 |                 | DTMF auto disconnect code, like connect code in 0x74 bit b7-b4 |
| ... |||||
| 0x7b | 1 | b3-b0 |                 | DTMF system delay, 150 ms to 2550 ms in steps of 160 ms<br>0=150, f=2550 |
| 0x7c | 1 | b7-b4 |                 | DTMF unit horn duration, 2 sec to 58 sec in steps of 4 sec, or infinite<br>0=infinite, 1=2, f=58 |
|      |   | b3-b0 |                 | DTMF unit lights duration, 16 sec to 240 sec in steps of 16 sec, or infinite<br>0=infinite, 1=16, f=240 |
| ... |||||
| 0xa0 | 1 | b5-b0 |                 | Single-tone frequency generator - duration, 100s of ms, 200ms to 6300ms |
| 0xa1 | 14 |      |                 | Single tone frequency generator - tone frequencies ST1-ST16<br>Frequency is represented as an integer <a1>, and the resulting tone is `900 + (25 * ((<a1> - 2) / 2)`<br>The low order bit of each of these 14 bytes is reserved to hold the patterns for ST8 and ST16; the rest of the tone entries have most of a byte to themselves. |
| 0xaf | 1 | b7    |                 | 1=Single tone frequency generator - Suppress alert tone during tone TX |
| ... |||||
| 0x100 | varies ||| Start of Mode table |
| 0x700<br>0x1e00 | 240<br>??? | |PL_tbl|PL table, 2k EEPROM, 0x700 = 0x100 + (64 * ModeTblEntryLen)<br>PL table, 8k EEPROM, 0x1e00 = 0x100 + (309 * ModeTblEntryLen) |
| 0x7f2<br>0x1ff2 | 10 |||Radio serial number, 2K EEPROM<br>Radio serial number, 8K EEPROM|
| 0x7fc<br>0x1ffc | 2 ||| Two ASCII bytes "0 " observed.  Serial number printed on the radio does not have the "0", CP revision perhaps? |

## Mode table

The Mode table varies in size based on the size of the EEPROM and the size of a single mode entry.  The sizes below assume
there's nothing between the end of the mode table and the start of the PL table.  If this assumption is not correct then
there will be fewer entries.
 
Observed in factory code plugs: 2k ROMs have 0x20 for maxent; 8k have 0x40.  Special (SP0x) RSS and firmware is required for 128 mode support.  There was a 256 mode SP RSS and firmware also.  Perhaps (some of) the extra space is reserved for option modes?

| EEPROM Size | Mode table Entries | Generated by ||
| - | - | - | - |
| 2k | 64  ?| RSS 6.00.00 | But only 32 modes are supported by RSS? |
| 8k | 309 ?| RSS 6.00.00 | But only 64 modes are supported by RSS? |

Each entry in the mode table contains ModeTblEntryLen bytes which is typically 24.
The standard 24 byte entry supports a non priority scan list with up to 64 modes.

| Offset | Bytes | Bits ||
| --- | --- | --- | --- |
| 0x00 | 3 |       | RX synthesizer programming bits |
|      |   | b7-b6 | Synthesizer program: B1-B0 |
|      |   | b5-b0 | Synthesizer program: A5-A0 |
| 0x01 |   | b7-b0 | Synthesizer program: B9-B2 |
| 0x02 |   | b7    | ? |
|      |   | b6    | MPU crystal frequency shift |
|      |   | b5-b4 | Synthesizer program: C1-C0 |
|      |   | b3-b2 | Synthesizer program: V1-V0 |
|      |   | b1-b0 | Synthesizer program: R1-R0 (on low band, X0 extender enable instead of R0) |
| 0x03 | 3 |       | TX synthesizer programming bits |
|      |   | b7-b6 | Synthesizer program: B1-B0 |
|      |   | b5-b0 | Synthesizer program: A5-A0 |
| 0x04 |   | b7-b0 | Synthesizer program: B9-B2 |
| 0x05 |   | b7    | ? |
|      |   | b6    | ? |
|      |   | b5-b4 | Synthesizer program: C1-C0 |
|      |   | b3-b2 | Synthesizer program: V1-V0 |
|      |   | b1-b0 | Synthesizer program: R1-R0 (on low band, X0 extender enable instead of R0) |
| 0x06 | 1 |       | Index into PL table for Rx/Tx tone/code |
| 0x07 | 1 | b7    | 1 = PTT NOT allowed |
|      |   | b6-b0 | Tx timeout timer<br>0=None, otherwise timeout in units of 5 seconds |
| 0x08 | 1 | b7    | 1=MPL for Rx tone/code |
|      |   | b6    | ??? |
|      |   | b5    | ??? |
|      |   | b4-b3 | Talkback scan 00=Off, 01=not used, 10=On, 11=Operator select |
|      |   | b2    | Scan Type 0=Carrier squelch, 1=Coded |
|      |   | b1-b0 | Scanning 0=Off, 01=not used, 10=On, 11=Operator select |
| 0x09 | 1 | b7    | 1=MPL for Rx tone/code |
|      |   | b6    | 1=MPL for Tx tone/code |
|      |   | b5    | ??? |
|      |   | b4    | ??? |
|      |   | b3    | 1=reverse burst enabled |
|      |   | b2    | ??? |
|      |   | b1-b0 | Mute/unmute type 00=STD/STD, 01=not used, 10=AND/STD, 11=AND/OR |
| 0x0a | 1 | b7    | ??? |
|      |   | b6    | ??? |
|      |   | b5    | ??? |
|      |   | b4    | 1=extender on (lowband only) ??|
|      |   | b3    | ??? |
|      |   | b2    | DTMF unit - enable mode-slaved DTMF unit call |
|      |   | b1    | DTMF unit - mode slaved telephone interconnect RX |
|      |   | b0    | DTMF unit - mode slaved telephone interconnect TX |
| 0x0b | 1 |       | Priority 1 scan mode |
| 0x0c | 1 |       | Priority 2 scan mode |
| 0x0d | 3 |       | talk around TX synthesizer programming bits (like 0x00-0x03?) |
| 0x10 | 8 |       | Non priority (NP) scan list bit map |

## Synthesizer programming bits

5 values are needed to program the synthesizer  to generate the needed VCO frequency.  This values are A, B, C, V and R.

The VCO frequency generated is defined by this formula
```
f(vco) = ((((64 * A) + (63 * B)) * 3 ) + C(table)) * f(ref)
```

The V bits select the frequency range for the VCO.

Very detailed information on this can be found here: http://www.onfreq.com/syntorx/syntorx/SyntorX_Code_Plug.html

Remember this information is for the Syntor X, not the X9000 but the RF circuitry is the same.  Only the way the calculated bits are packed into the code plug is different for the X9000.

| Offset | Bits | Description |
| --- | --- | --- |
| 0 | b7-b6 | LS 2 bits of B |
|   | b5-b0 | A |
| 1 | b7-b0 | MS 8 bits of B |
| 2 | b7-b6 | V |
|   | b5-b4 | S |
|   | b3-b2 | C |
|   | b1-b0 | R - reference frequency 01: 6.25 KHz, 10: 4.1666 Khz, 11: 5 Khz |

## PL/MPL table

The PL/MPL table consists of ?? 4 byte entries. The first 2 bytes are for the receiver, the last 2 bytes are for the transmitter.

The first 16 entries are reserved for MPL usage, the remaining entries are indexed by offset 7 of the mode entry.

RxTone frequency = 61.22666 * Rx multiplier
TxTone frequency = 17.70666 * Tx multiplier

PL tones range from 67.0 to 254.1 hz or 0x9006 to 0xb0ac for rx and 0x84a2 to 0x9193 for tx.

PL tones are probably distinguished from DPL tones by the top 2 bits of the entry, for DPL
I believe they are always 11.

DPL codes are the same for Rx and Tx.  The actual encoding format is unknown.

Example DPL codes

| Code | Value in PL table |
|-|-|
|023|0xf864|
|025|0xfc54|
|026|0xf434|
|031|0xfc4c|
|...||
|116|0xf039|
|125|0xf855|
|131|0xf84d|
|...||
|244|0xe912|
|245|0xfd52|
|251|0xfd4a|
|...||
|411|0xecc8|
|412|0xe4a8|
|413|0xf0e8|
|...||
|734|0xe99d|
|743|0xf5e3|
|754|0xfd9b|

## X9000 RSS version 6.00.00 RDT file layout

| Start | Bytes | ||
| --- | --- | --- | --- |
| 0x0000 | 1 | | value 0x01 |
| 0x0001 | 8192 | | binary Code Plug data |
| 0x2001 | 1 | RadioRange | Radio range (see below) |

## RadioRange to BandBM

| Radio Range| BandBM | Frequencies |
| --- | --- | --- |
|0x1|0x15|29.7-50.0|
|0x2|0x14|136-154|
|0x3|0x14|148-172|
|0x4|0x14|148-174|
|0x5|0x14|150-174|
|0x6|0x14|406-420|
|0x7|0x14|420-430|
|0x8|0x14|450-470|
|0x9|0x14|470-488|
|0xa|0x14|482-500|
|0xb|0x14|494-512|
|0xc|0x14|806-870|
