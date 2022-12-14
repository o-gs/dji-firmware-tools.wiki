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

DJI Intelligent Flight Battery for P2 is a 5600mAh, 11.1V LiPo 3S battery, supporting up to
25 minutes of flight time. The battery also has built-in sensors and LEDs that let you know
the status and remaining power.

The battery management system chip communicates with Naza Flight Controller using
[SMBus](https://en.wikipedia.org/wiki/System_Management_Bus) protocol, which in turn is
deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| DJI07 V12 20130929 |  |
| DJI07 V13 20131028 |  |

# Parts

## Version DJI0617 Rev 04 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| BM3328 | 1 |  | 2-4 Cells Lithium Battery Gas Gauge Management and Protection IC |
| TPS1AH FDMS | 4 |  | N-channel power MOSFET; markings uncertain |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| unknown | [[m1100\|Firmware m1100]] |  |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| P- High Current Soldering Pads | Power output wire of the battery |
| B- High Current Soldering Pads | Battery cells connection |
| TS Soldering Pads | Temperature sensor connection |
| 6-pin Balancer and comms con. | Contains connections for cells balancing, plus wires for the communication interface connected to Naza FC. |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a DJI07 V12 board:

[![P330 Battery Intelligent board v12 A top](P330-photos/P330-Battery-Intellig-boardv12a-top-mq.jpg)](P330-photos/P330-Battery-Intellig-boardv12a-top.png)

Bottom of the DJI07 V12 board:

[![P330 Battery Intelligent board v12 A bottom](P330-photos/P330-Battery-Intellig-boardv12a-btm-mq.jpg)](P330-photos/P330-Battery-Intellig-boardv12a-btm.png)

Top of another DJI07 V13 board:

[![P330 Battery Intelligent board v13 A top](P330-photos/P330-Battery-Intellig-boardv13a-top-mq.jpg)](P330-photos/P330-Battery-Intellig-boardv13a-top.png)

Bottom of the DJI07 V13 board:

[![P330 Battery Intelligent board v13 A bottom](P330-photos/P330-Battery-Intellig-boardv13a-btm-mq.jpg)](P330-photos/P330-Battery-Intellig-boardv13a-btm.png)

# Schematics

No schematics available.
