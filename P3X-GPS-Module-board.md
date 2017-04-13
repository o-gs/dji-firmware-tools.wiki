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

The GPS module provides the Flight Controller with current GPS coordinates.

# Variants

There are multiple versions of the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| P00857 | Version with u-blox markings on the chip. |
| P01100.06 | Version with Dji markings on the chip. |

# Parts

## Version P00857 components

| Marking               | Amt. | Function | Specification |
| --------------------- | ----:| ---------------------- | --------------- |
| u-blox NEO-6Q-0-0001  | 1 | stand-alone GPS receiver, 50 Channels | [Datasheet](https://www.u-blox.com/sites/default/files/products/documents/NEO-6_DataSheet_(GPS.G6-HW-09005).pdf) |

## Version P01100.06 components

| Marking               | Amt. | Function | Specification |
| --------------------- | ----:| ---------------------- | --------------- |
| Dji GPS-M2 v1.0 1409  | 1 | GPS receiver, suspiciously similar to u-blox, but with different markings.  |  |

# Programming

While the NEO-6Q module contains internal ROM and is programmable, there is no capability of updating GPS firmware via P3X/P3S firmware package.

# External interfaces

Connector on the board is:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 5-wire connection | Used to supply power to the GPS unit and provide communication with the flight controller. UART 3-wire serial interface is used for the communication. |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| bottom side upper pad | Only exists in some variants of the board. |
| bottom side lower pad A |  |
| bottom side lower pad B |  |

# Board view

Top of the v1 board, antenna visible:

[![GPS Module board v1 top](P3X-photos/P3X-GPS-Module-boardv1-top-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv1-top.png)

Bottom of the v1 board, SMD components visible:

[![GPS Module board v1 bottom](P3X-photos/P3X-GPS-Module-boardv1-btm-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv1-btm.png)

Top of the v6 board:

[![GPS Module board v6 top](P3X-photos/P3X-GPS-Module-boardv6-top-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv6-top.png)

Bottom of the v6 board:

[![GPS Module board v6 bottom](P3X-photos/P3X-GPS-Module-boardv6-btm-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv6-btm.png)

# Schematics

No schematics available.
