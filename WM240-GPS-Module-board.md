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
| P03125.06 |  |

# Parts

## Version P03125.06 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| D G304 | 1 |  | Ceramic patch antenna for GNSS band; likely by INPAQ |  |

# Programming

The u-blox modules are programmable, but there is no capability of updating GPS firmware via WM240 firmware package.

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| todo | n/a |  |

# External interfaces

Connector on the board is:

| Marking               | Overview |
| --------------------- | ---------------------- |
| todo |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P03125.06 board, antenna visible:

[![GPS Module board v6 top](WM240-photos/WM240-GPS-Module-boardv6a-top-mq.jpg)](WM240-photos/WM240-GPS-Module-boardv6a-top.png)

Bottom of the P03125.06 board, GPS chipset visible:

[![GPS Module board v6 bottom](WM240-photos/WM240-GPS-Module-boardv6a-btm-mq.jpg)](WM240-photos/WM240-GPS-Module-boardv6a-btm.png)

# Schematics

No schematics available.
