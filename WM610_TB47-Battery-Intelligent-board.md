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

DJI TB47 Intelligent Flight Battery for WM610 is a 4500mAh, 22.2V LiPo 6S battery, supporting up to 18 minutes of flight time.
The battery also has built-in sensors and bright LEDs that let you know the status and remaining power.
It contains automatic discharge feature to avoid swelling (fully charged LiPo cells release hydrogen). Permanent Failure feature is also there, but disabled.

The battery management system chip is queried for data by a small micro-controller (TI MSP430) through a [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System). That micro-controller sends updates to the FC in regard to current battery status.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| DJI0538-1,REV.06 | Board additionally marked 2014-12-20 R50A. |

# Parts

## Version DJI0617 Rev 04 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TI 62AVLRT G4 MSP430(TM) REV A G2755 | 1 |  | Texas Instruments MSP430 MCU is used to control the battery and external interfaces. | [description](http://www.ti.com/microcontrollers/msp430-ultra-low-power-mcus/overview.html) [datasheet](http://www.ti.com/lit/ds/symlink/msp430g2755.pdf) |
| BQ78350 TI 63K G4 D039 | 1 |  | Companion CEDV Fuel Gauge Battery Management Controller for bq76940 | [description](https://www.ti.com/product/BQ78350) |
| BQ7693000 TI 63T G4 AV6K | 1 |  | 6 to 10-Series Cell Li-Ion and Li-Phosphate Battery Monitor | [description](https://www.ti.com/product/BQ76930) |
| X1CV 33 | 3 |  |  |  |
| X1FX 13 | 3 |  |  |  |
| W9 | 6 |  |  |  |
| WL | 1 |  |  |  |
| 0 1L70S 1= | 1 |  |  |  |
| 7002 / K72 80 | 3 |  |  |  |
| AON 6240 BA6R1E | 1 |  |  |  |
| R002 | 2 |  | 20mOhm SMD resistor; for current measurement |  |
| 121 | 6 |  | 120Ohm SMD resistor |  |
| 101 | 6 |  | 100Ohm SMD resistor |  |
| 105 | 1 |  | 1MOhm SMD resistor |  |
| 0 | 3 |  | SMD fuse |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| unknown | [[m1100\|Firmware m1100]] | First battery model. |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a DJI0538-1,REV.06 board:

[![TB47 Battery Intelligent board v6 A top](WM610-photos/WM610_TB47-Battery-boardv6a-top-mq.jpg)](WM610-photos/WM610_TB47-Battery-boardv6a-top.png)

Bottom of the DJI0538-1,REV.06 board:

[![TB47 Battery Intelligent board v6 A bottom](WM610-photos/WM610_TB47-Battery-boardv6a-btm-mq.jpg)](WM610-photos/WM610_TB47-Battery-boardv6a-btm.png)

Bottom of an unknown DJI0538-1 board, with two MOSFETs desoldered:

[![TB47 Battery Intelligent board v6 B bottom](WM610-photos/WM610_TB47-Battery-boardv6b-btm-mq.jpg)](WM610-photos/WM610_TB47-Battery-boardv6b-btm.png)

# Schematics

No schematics available.
