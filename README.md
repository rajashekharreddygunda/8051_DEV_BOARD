# LeetCode on an 8051

8 KB of flash. 256 bytes of RAM. An 8-bit CPU.

I designed this AT89S52 development board to find out how far an MCS-51 microcontroller can go. To test it, I solve relevant LeetCode problems in firmware, where memory and speed limits are very real.

An onboard ATmega328PB acts as the programmer, so you can flash the 8051 over USB using AVRDUDE and ISP.

## Features

- **Target MCU:** AT89S52 (DIP-40) with an 11.0592 MHz crystal
- **Programmer:** ATmega328PB (16 MHz) with a CH340X USB-to-UART bridge
- **Display:** 16x2 character LCD (WC1602A) with contrast trimmer
- **Input:** 4x4 push-button keypad and a manual reset button
- **Indicators:** five user LEDs, plus Success and Failure LEDs
- **Power:** 5 V from USB-B, with a 500 mA resettable fuse and USBLC6 ESD protection
- **PCB:** 2 layers, 101 x 101 mm, designed in KiCad


## Jumpers

Each jumper's centre pin goes to the AT89S52.

| Jumper | Position 1–2 | Position 2–3 |
|---|---|---|
| JP1, JP2 | Not connected | LED |
| JP3, JP4, JP5 | **Programming** (ISP) | **Run** (LED) |
| JP6 | **Programming** (reset from ATmega) | **Run** (manual and power-on reset) |

## Headers

| Pin | J2 (ATmega328PB ICSP) | J3 (8051 expansion) |
|---|---|---|
| 1 | GND | GND |
| 2 | SCK | P3.5 |
| 3 | MISO | P3.3 |
| 4 | MOSI | P3.1 (TXD) |
| 5 | RESET | P3.0 (RXD) |
| 6 | +5V | +5V |
