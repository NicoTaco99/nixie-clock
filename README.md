# Nixie Clock

A four-digit clock that shows hours and minutes on four IN-14 Nixie tubes. Everything is on one custom PCB built from discrete components: an ESP32-S3 module, a DS3231 real-time clock, four K155ID1 Nixie drivers and a 5 V to 170 V boost converter, all powered and programmed through one USB-C connector.

Team Nixie Clock: Nicolas Lucero and Andy Hernandez
ECET 230 Electronics Manufacturing, New Jersey Institute of Technology, Fall 2026

> **Warning:** this board makes up to 170 V DC. Do not touch the boost converter or tube area while it is powered, and wait a minute after unplugging for the high voltage to bleed off.

## Features

- Hours and minutes (HH:MM) on four IN-14 tubes, one K155ID1 driver per tube, no multiplexing
- DS3231 real-time clock with a CR1220 backup cell, so the time survives unplugging
- Brightness control with a rotary encoder (PWM on the tube anodes)
- Time setting with the encoder or over USB
- One USB-C connector for both 5 V power and programming

## Repository map

| Folder or file | What is in it |
|---|---|
| [docs/Original_Project_Definition.pdf](docs/Original_Project_Definition.pdf) | Original project definition |
| [docs/Limits_and_Design_Decisions.pdf](docs/Limits_and_Design_Decisions.pdf) | Voltage and current limits of every major part, key calculations and major design decisions |
| [docs/logbook-files/](docs/logbook-files/) | Logbook: first drawing, block diagrams, prototype plan, part selection, to-do list and group notes |
| [docs/images/](docs/images/) | Block diagrams and wiring diagram |
| [hardware/KiCad/](hardware/KiCad/) | KiCad project (schematic and PCB) with all custom libraries |
| [hardware/Fabrication Files/](<hardware/Fabrication Files/>) | Gerber and drill files, BOMs and schematic PDF |
| [hardware/README.md](hardware/README.md) | How to order the PCB and what each hardware file is |
| [firmware/](firmware/) | ESP32-S3 firmware and how to compile and upload it |

## Quick start

1. Order the PCB with `hardware/Fabrication Files/NixieClock_Gerbers.zip` ([hardware/README.md](hardware/README.md)).
2. Order the parts in `hardware/Fabrication Files/Nixie_Clock_BOM_Part_Numbers.xlsx` and assemble the board.
3. Compile and upload the firmware ([firmware/README.md](firmware/README.md)).
4. Plug in a USB-C adapter rated 5 V, 2 A or more, and set the time with the rotary encoder.

## Credits and license

- The 5 V to 170 V boost converter is adapted from the **Nixie-tube-supply** project by Andrei Trafimau and Javad Nematli (https://github.com/jnematli/Nixie-tube-supply), released under the GNU GPL v3. We changed it to run from 5 V instead of 9 V (see [Limits_and_Design_Decisions.pdf](docs/Limits_and_Design_Decisions.pdf)).
- The ESP32-S3 support circuit follows the Espressif ESP32-S3 Schematic Checklist and the Waveshare ESP32-S3-DEV-KIT-N8R8 schematic.
- The DS3231 support circuit follows the Adafruit DS3231 Precision RTC Breakout.
- The firmware uses the RTClib library by Adafruit.

Because the boost converter is based on a GPL-3.0 design, this whole repository (hardware, firmware and documents) is released under the **GNU General Public License v3.0**. See [LICENSE](LICENSE).
