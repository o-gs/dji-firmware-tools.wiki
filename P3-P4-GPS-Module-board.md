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

The GPS module receives messages from [GNSS satellites](https://en.wikipedia.org/wiki/GNSS) and provides the Flight Controller with current global coordinates.

The GPS [Patch Antenna](https://en.wikipedia.org/wiki/Patch_antenna) usually has factory cut-ins to improve impedance match. One corner of the antenna is also cut, to widen bandwidth. The antenna is excited through a coaxial line, from other side of the board.

# Variants

There are multiple versions of the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| WM320_GPS_V3_PCB | In the drone submitted for FCC certification. |
| P00857 | Version with u-blox markings on the chip. |
| P01100.06 | Version with Dji markings on the chip. |
| P01100.08 | Minor update. |

# Parts

## Version P00857 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| u-blox NEO-6Q-0-0001  | 1 |  | stand-alone GPS receiver, 50 channels | [Datasheet](https://www.u-blox.com/sites/default/files/products/documents/NEO-6_DataSheet_(GPS.G6-HW-09005).pdf) |
| INPAQ G173 | 1 |  | Ceramic patch antenna for GNSS band |  |

## Version P01100.0? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Dji GPS-M2 v1.0 1409  | 1 |  | Rebranded u-blox NEO-M8N-0 GNSS receiver, 72 channels, up to 3 GNSS (GPS, Galileo, GLONASS, BeiDou).  | [Description](https://www.u-blox.com/en/product/neo-m8-series) [Datasheet](https://www.u-blox.com/sites/default/files/NEO-M8-FW3_DataSheet_%28UBX-15031086%29.pdf) |
| INPAQ G173 | 1 |  | Ceramic patch antenna for GNSS band |  |

# Programming

The u-blox modules are programmable, but there is no capability of updating GPS firmware via P3X/P3S firmware package.

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| NEO-6Q | n/a | The software computes and sends GPS coordinates according to configuration; the module contains internal ROM, factory programmed. |
| NEO-M8N | [[u-blox M8 Firmware\|Firmware ublox M8]] | The software computes and sends GNSS coordinates according to configuration; module allows programming via serial interface. |

# External interfaces

Connector on the board is:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 5-wire 1.25mm connector | Used to supply power to the GPS unit and provide communication with the flight controller. UART 3-wire serial interface is used for the communication. |

## 5-wire 1.25mm connector pinout

| Pin | Color | Function |
| --- | ----- | -------- |
| 0 | red | +3.3V |
| 1 | black | GND |
| 2 | yellow | TX (3.3V) |
| 3 | brown | RX (3.3V) |
| 4 | orange | interrupt (5Hz) |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| bottom side upper pad | Only exists in some variants of the board. |
| bottom side lower pad A |  |
| bottom side lower pad B |  |

# Board view

Top of a WM320_GPS_V3_PCB board, antenna visible:

[![GPS Module board v3 top](P3X-photos/P3X-GPS-Module-boardv3-top-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv3-top.png)

Bottom of the WM320_GPS_V3_PCB board, SMD components visible:

[![GPS Module board v3 bottom](P3X-photos/P3X-GPS-Module-boardv3-btm-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv3-btm.png)

Top of a P00857 board, antenna visible:

[![GPS Module board v1 top](P3X-photos/P3X-GPS-Module-boardv1-top-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv1-top.png)

Bottom of the P00857 board, SMD components visible:

[![GPS Module board v1 bottom](P3X-photos/P3X-GPS-Module-boardv1-btm-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv1-btm.png)

Top of a P01100.06 board:

[![GPS Module board v6 top](P3X-photos/P3X-GPS-Module-boardv6-top-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv6-top.png)

Bottom of the P01100.06 board:

[![GPS Module board v6 bottom](P3X-photos/P3X-GPS-Module-boardv6-btm-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv6-btm.png)

Top of a P01100.08 board:

[![GPS Module board v8 top](P3X-photos/P3X-GPS-Module-boardv8-top-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv8-top.png)

Bottom of the P01100.08 board:

[![GPS Module board v8 bottom](P3X-photos/P3X-GPS-Module-boardv8-btm-mq.jpg)](P3X-photos/P3X-GPS-Module-boardv8-btm.png)

Top of another P01100.08 board, from Phantom 4:

[![GPS Module board v8 A top](WM330-photos/WM330-GPS-Module-boardv8a-top-mq.jpg)](WM330-photos/WM330-GPS-Module-boardv8a-top.png)

Bottom of the P01100.08 board:

[![GPS Module board v8 A bottom](WM330-photos/WM330-GPS-Module-boardv8a-btm-mq.jpg)](WM330-photos/WM330-GPS-Module-boardv8a-btm.png)

# Schematics

The following schematics were made by enthusiasts:
* [Phantom 3 Pro Overview (simplified schematic) - KiCad/PDF](https://github.com/mefistotelis/dji-hardware-schematics/blob/master/phantom_3_pro_overview/phantom_3_pro_overview.pdf)
