# Notice

Nixie Clock
Copyright (C) 2026 Nicolas Lucero and Andy Hernandez

This project is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY, without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the LICENSE file for details.

## Third-party work used in this project

| Work | Author | License | How we used it |
|---|---|---|---|
| Nixie-tube-supply (https://github.com/jnematli/Nixie-tube-supply) | Andrei Trafimau and Javad Nematli | GNU GPL v3 | Base design for our MAX1771 boost converter, modified for a 5 V input |
| RTClib (https://github.com/adafruit/RTClib) | Adafruit Industries | MIT | Library the firmware uses to talk to the DS3231 |
| Adafruit DS3231 Precision RTC Breakout | Adafruit Industries | Open hardware | Reference for the DS3231 support circuit |
| ESP32-S3 Schematic Checklist | Espressif Systems | Public documentation | Reference for the ESP32-S3 module support circuit |
| Coilcraft MSS1278H footprint (SamacSys_Parts library) | Coilcraft and SamacSys | Free CAD download | PCB footprint for inductor L2 |

## Safety

This board generates up to 170 V DC. Anyone who builds or uses it does so at their own risk.
