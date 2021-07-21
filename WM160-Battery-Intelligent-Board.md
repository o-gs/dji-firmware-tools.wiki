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

TODO

DJI Intelligent Flight Battery for Mavic Mini is a 2400mAh, 7.2V LiIon-2s battery, supporting up to 30 minutes of flight time. The battery also has built-in sensors which let you know the status and remaining power. It contains Permanent Failure feature which disables the battery in case of damage or unexpected behavior of cells.

The battery management system chip (TI BQ9003) communicates with FC directly, through [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System), with some small modifications introduced by DJI.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP001970.02 |  |

# Parts

## Version PP001970.02 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| BQ9003 | 1 | TSSOP-30 | Li-Ion Battery Pack Manager; the specific chip was only made available by TI for a few customers, but it is relatively similar to BQ40Z50. The DJI-modified firmware presents the chip as BQ40z307. |  |
| CON | 1 | | MSD-DB01F-6T, MISTA Pitch 2.0mm 6Pin connector | [description](http://www.mista-connector.com/pd.jsp?id=28) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| BQ9003 | [[m1100\|Firmware m1100]] | Battery Management System chip firmware. |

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

Top of a PP001970.02 board:

[![WM160 Battery Intelligent board v2 top](WM160-photos/WM160-Battery-Intellig-boardv2a-top-mq.jpg)](WM160-photos/WM160-Battery-Intellig-boardv2a-top.png)

Bottom of the PP001970.02 board:

[![WM160 Battery Intelligent board v2 bottom](WM160-photos/WM160-Battery-Intellig-boardv2a-btm-mq.jpg)](WM160-photos/WM160-Battery-Intellig-boardv2a-btm.png)

# Schematics

No schematics available.
