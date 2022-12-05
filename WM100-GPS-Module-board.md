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

The GPS module provides the Flight Controller with current [GNSS](https://en.wikipedia.org/wiki/GNSS) coordinates.

The GPS [Patch Antenna](https://en.wikipedia.org/wiki/Patch_antenna) usually has factory cut-ins to improve impedance match. One corner of the antenna is also cut, to widen bandwidth. The antenna is excited through a coaxial line, from other side of the board.

# Variants

There are multiple versions of the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| P02119.05 | First known version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| DJI G116 | 1 |  | Ceramic patch antenna for GNSS band; likely rebranded INPAQ |  |

# Programming

The u-blox modules are programmable, but there is no capability of updating GPS firmware via drone firmware package.

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| TODO |  | The software computes and sends GNSS coordinates according to configuration; module allows programming via serial interface. |

# External interfaces

Connector on the board is:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P02119.05 board:

[![GPS Module board v5 A top](WM100-photos/WM100-GPS-boardv5a-top-mq.jpg)](WM100-photos/WM100-GPS-boardv5a-top.png)

Bottom of the P02119.05 board:

[![GPS Module board v5 A bottom](WM100-photos/WM100-GPS-boardv5a-btm-mq.jpg)](WM100-photos/WM100-GPS-boardv5a-btm.png)

Top of another P02119.05 board:

[![GPS Module board v5 B top](WM100-photos/WM100-GPS-boardv5b-top-mq.jpg)](WM100-photos/WM100-GPS-boardv5b-top.png)

Bottom of the P02119.05 board:

[![GPS Module board v5 B bottom](WM100-photos/WM100-GPS-boardv5b-btm-mq.jpg)](WM100-photos/WM100-GPS-boardv5b-btm.png)

# Schematics

No schematics available.
