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
| P02586.T8.02 | The first version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| 119 | 1 |  | Ceramic patch antenna for GNSS band; likely by INPAQ |  |

# Programming

The u-blox modules are programmable, but there is no capability of updating GPS firmware via WM230 firmware package.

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

Top of a P02586.T8.02 board, antenna visible:

[![GPS Module board v8 top](WM230-photos/WM230-GPS-Module-boardv2a-top-mq.jpg)](WM230-photos/WM230-GPS-Module-boardv2a-top.png)

Bottom of the P02586.T8.02 board, SMD components visible:

[![GPS Module board v8 bottom](WM230-photos/WM230-GPS-Module-boardv2a-btm-mq.jpg)](WM230-photos/WM230-GPS-Module-boardv2a-btm.png)

# Schematics

No schematics available.
