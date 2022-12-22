### Table of Contents
[Function](#function)  
[Variants](#variants)  
[Parts](#parts)  
[Programming](#programming)  
[External interfaces](#external-interfaces)  
[Service interfaces](#service-interfaces)  
[Board view](#board-view)  
[Schematics](#schematics)  

# Function

The board contains all processing units of Tello. It contains Flight Controller, but also sensors processing and VPS, plus the main video and FPV pipeline, motor drivers, and wifi transceiver too.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP000145.06 | The first version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Movidius MA2155 743-C1 S743JL17 | 1 | VF2BGA225 | Movidius Myriad VPU, 600MHz, PWM outputs; controls all cameras and intelligent functions of the drone | [description](https://ark.intel.com/content/www/us/en/ark/products/204771/intel-movidius-myriad-2-vision-processing-unit-1gb.html) [article](https://web.archive.org/web/20170812103604if_/http://uploads.movidius.com/1441734361-Micro-35-02-Moloney.pdf) |
| Marvell 88W8801-NMD2 K85JWA.01JW 1828 B0P TW | 1 |  | 2.4 GHz band Wi-Fi 4 1x1 System-on-Chip for High Throughput data rates | [description](https://www.nxp.com/products/wireless/wi-fi-plus-bluetooth/88w8801-2-4-ghz-single-band-1x1-wi-fi-4-802-11n-solution:88W8801) |
| SN 1708031 TI 8B8 A0HF | 1 | QFN | Texas Instruments OPT3101 or similar; Proximity and Distance Sensor AFE |  |
| BQ24259 TI 7A8 AD1R | 1 | QFN | BQ24259 I2C Controlled 2A Single Cell USB Charger | [datasheet](https://www.ti.com/lit/ds/symlink/bq24259.pdf) |
| ACTIVE 8846QM JH 381 | 1 |  | Active-Semi Advanced PMIC for Multi-Core Application Processors | [description](https://www.qorvo.com/products/p/ACT8846) |
| G AJ1826 25LC640WIG C7T892 | 1 | TSSOP-44 | GigaDevice 25LC640 64K SPI Bus Serial NOR EEPROM | [description](https://www.gigadevice.com/products/memory/flash/spi-nor/) |
| 2R2 | 2 |  | Inductor for Buck Converter |  |
| 3R3 | 4 |  | Inductor for Buck Converter powering each motor |  |
| T120 PF9U | 1 |  | Quartz oscillator |  |
| SV4 ED / S34 | 4 |  |  |  |
| 1C w7o | 4 | DFN-8 | MOSFET power transistor; one for each motor |  |
| BARO | 1 | 10-pad HLGA-10L 2x2mm | Dual full-scale, 1260hPa and 4060hPa, absolute digital output barometer; type recognized by look only | [description](https://www.st.com/en/mems-and-sensors/ilps22qs.html) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| 25LC640 + MA2100A | [[m0802\|Firmware m0802]] | Flight control and intelligent flight functions. |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO  |  |

# Board view

Top of a PP000145.06 board:

[![WM004 Main Processing Core board v6 A top](WM004-photos/WM004-Main-Processing-Core-boardv6a-top-mq.jpg)](WM004-photos/WM004-Main-Processing-Core-boardv6a-top.png)

Bottom of the PP000145.06 board:

[![WM004 Main Processing Core board v6 A bottom](WM004-photos/WM004-Main-Processing-Core-boardv6a-btm-mq.jpg)](WM004-photos/WM004-Main-Processing-Core-boardv6a-btm.png)

Top of another PP000145.06 board:

[![WM004 Main Processing Core board v6 B top](WM004-photos/WM004-Main-Processing-Core-boardv6b-top-mq.jpg)](WM004-photos/WM004-Main-Processing-Core-boardv6b-top.png)

Bottom of the PP000145.06 board:

[![WM004 Main Processing Core board v6 B bottom](WM004-photos/WM004-Main-Processing-Core-boardv6b-btm-mq.jpg)](WM004-photos/WM004-Main-Processing-Core-boardv6b-btm.png)

# Schematics

No schematics available.
