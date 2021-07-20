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

DJI Intelligent Flight Battery for Mavic 2 is a 3850mAh, 15.4V LiPo-4s battery, supporting up to 31 minutes of flight time. The battery also has built-in sensors and LEDs which let you know the status and remaining power. It contains automatic discharge feature to avoid swelling (fully charged LiPo cells release hydrogen), and Permanent Failure feature which disables the battery in case of damage or unexpected behavior of cells.

The battery management system chip (TI BQ9003) communicates with FC directly, through [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System), with some small modifications introduced by DJI.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP000062.05 |  |

# Parts

## Version PP000062.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| BQ9003 | 1 | TSSOP-30 | Li-Ion Battery Pack Manager; the specific chip was only made available by TI for a few customers, but it is relatively similar to BQ40Z50. The DJI-modified firmware presents the chip as BQ40z307. |  |
| 1C530l Prm 1829 C2 481000 | 4 | | Nexperia N-channel 30V 1.55mOhm logic level MOSFET in LFPAK using NextPower technology | [description](https://www.nexperia.com/products/mosfets/power-mosfets/PSMN1R5-30YLC.html) |
| 102 | 1 | | SMD Resistors |  |
| 2m0 | 2 | | SMD Resistors |  |
| CD | 1 | |  |  |
| CON | 1 | | MSD-DB05F-10P, MISTA Pitch 2.5mm 10Pin connector | [description](http://www.mista-connector.com/pd.jsp?id=8) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| BQ9003 | [[m1100\|Firmware m1100]] | Battery Management System chip firmware. |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 10-slab EXT PWR | External connector of the battery; provides power input and output, and serial interface. |

## External connector of the battery

Here is the connector pinout:

| Pin | Function |
| --- | --- |
| 1 | PACK+ |
| 2 | PACK+ |
| 3 | PACK+ |
| 4 | PACK+ |
| 5 | sda/scl? |
| 6 | scl/sda? |
| 7 | GND |
| 8 | GND |
| 9 | GND |
| 10 | GND |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a PP000062.05 board:

[![WM240 Battery Intelligent board v6 top](WM240-photos/WM240-Battery-Intellig-boardv5a-top-mq.jpg)](WM240-photos/WM240-Battery-Intellig-boardv5a-top.png)

Bottom of the PP000062.05 board:

[![WM240 Battery Intelligent board v6 bottom](WM240-photos/WM240-Battery-Intellig-boardv5a-btm-mq.jpg)](WM240-photos/WM240-Battery-Intellig-boardv5a-btm.png)

# Schematics

No schematics available.
