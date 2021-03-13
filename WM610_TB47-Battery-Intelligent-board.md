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
| BQ78350 | 1 |  |  | [description](https://www.ti.com/product/BQ78350) |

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
