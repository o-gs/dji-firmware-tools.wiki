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

DJI Intelligent Flight Battery for Mavic Air is a 3375mAh, 11.55V LiPo-3s battery, supporting up to 21 minutes of flight time. The battery also has built-in sensors and LEDs which let you know the status and remaining power. It contains automatic discharge feature to avoid swelling (fully charged LiPo cells release hydrogen), and Permanent Failure feature which disables the battery in case of damage or unexpected behavior of cells.

The battery management system chip (TI BQ9003) communicates with FC directly, through [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System), with some small modifications introduced by DJI.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P02571.09 |  |

# Parts

## Version PP000062.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| BQ9003 | 1 | TSSOP-30 | Li-Ion Battery Pack Manager; the specific chip was only made available by TI for a few customers, but it is relatively similar to BQ40Z50. The DJI-modified firmware presents the chip as BQ40z307. |  |
| CON | 1 | | MSD-B03F-10P, MISTA Pitch 2.0mm 10Pin connector | [description](http://www.mista-connector.com/pd.jsp?id=10) |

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

Top of a P02571.09 board:

[![WM230 Battery Intelligent board v9 A top](WM230-photos/WM230-Battery-Intellig-boardv9a-top-mq.jpg)](WM230-photos/WM230-Battery-Intellig-boardv9a-top.png)

Bottom of the P02571.09 board:

[![WM230 Battery Intelligent board v9 A bottom](WM230-photos/WM230-Battery-Intellig-boardv9a-btm-mq.jpg)](WM230-photos/WM230-Battery-Intellig-boardv9a-btm.png)

# Schematics

No schematics available.
