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

The GPS [Patch Antenna](https://en.wikipedia.org/wiki/Patch_antenna) usually has factory cut-ins to improve impedance match. Two corners of the antenna are also cut, to widen bandwidth. The antenna is excited through a coaxial line, from other side of the board.

# Variants

There are multiple versions of the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP001374.05 | The first version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TODO | 1 |  |  |

# Programming

The u-blox modules are programmable, but there is no capability of updating GPS firmware via WM231 firmware package.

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

Top of a PP001374.05 board, antenna visible:

[![GPS Module board v5 top](WM231-photos/WM231-GPS-Module-boardv5a-top-mq.jpg)](WM231-photos/WM231-GPS-Module-boardv5a-top.png)

Bottom of the PP001374.05 board, SMD components visible:

[![GPS Module board v5 bottom](WM231-photos/WM231-GPS-Module-boardv5a-btm-mq.jpg)](WM231-photos/WM231-GPS-Module-boardv5a-btm.png)

# Schematics

No schematics available.
