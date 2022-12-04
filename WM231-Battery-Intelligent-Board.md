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

DJI Intelligent Flight Battery for Mavic Air 2 and Air 2s is a 3500mAh, 11.55V LiPo-3s battery, supporting up to 34 minutes of flight time. The battery also has built-in sensors and LEDs which let you know the status and remaining power. It contains automatic discharge feature to avoid swelling (fully charged LiPo cells release hydrogen), and Permanent Failure feature which disables the battery in case of damage or unexpected behavior of cells.

The battery management system chip (TI BQ9003) communicates with FC directly, through [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System), with some small modifications introduced by DJI.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP001354.05 |  |

# Parts

## Version PP000062.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| BQ9003 | 1 | TSSOP-30 | Li-Ion Battery Pack Manager; the specific chip was only made available by TI for a few customers, but it is relatively similar to BQ40Z50. The DJI-modified firmware presents the chip as BQ40z307. |  |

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

Top of a PP001354.05 board:

[![WM231 Battery Intelligent board v5 A top](WM231-photos/WM231-Battery-Intellig-boardv5a-top-mq.jpg)](WM231-photos/WM231-Battery-Intellig-boardv5a-top.png)

# Schematics

No schematics available.
