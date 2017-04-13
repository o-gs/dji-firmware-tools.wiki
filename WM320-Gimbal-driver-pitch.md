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

The Gimbal Driver Pitch board contains ICs to drive the Pitch Motor.

# Variants

Boards for P3X start from V3. Each pitch board variant has a corresponding [[roll board|WM320 Gimbal driver roll]] variant.

| Marking               | Overview |
| --------------------- | ---------------------- |
| Driver Pitch V3       | Phantom 3 Pro/Adv early |
| Driver Pitch V4       | Phantom 3 Pro/Adv update 1 |
| P009??.05 (V5)        | Phantom 3 Pro/Adv update 2 |

# Parts

## Version P009??.05 components

| Marking               | Amt. | Function | Specification |
| --------------------- | ----:| ---------------------- | --------------- |
| HV232Q 4CM  | 1 | 3.3V CAN transciever |  |
| ADEF 329  | 6 | MOSFET N-Channel 20V 1.5A |  |

# Programming

TODO

# External interfaces

There are two connectors on the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 14-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector |
| 10-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector |

# Service interfaces

The service pads marking and placement is identical to the [[Gimbal driver roll board|WM320 Gimbal driver roll]].

# Board view

Top of the v4 board:

[![WM320 Gimbal driver pitch v4 top](P3X-photos/WM320-Gimbal-driver-pitch-boardv4-top.png)](P3X-photos/WM320-Gimbal-driver-pitch-boardv4-top.png)

Bottom of the v4 board:

[![WM320 Gimbal driver pitch v4 bottom](P3X-photos/WM320-Gimbal-driver-pitch-boardv4-btm.png)](P3X-photos/WM320-Gimbal-driver-pitch-boardv4-btm.png)

Bottom of the v5 board:

[![WM320 Gimbal driver pitch v4 bottom](P3X-photos/WM320-Gimbal-driver-pitch-boardv5-btm.png)](P3X-photos/WM320-Gimbal-driver-pitch-boardv5-btm.png)

Bottom of the board in unknown version, but with chip markings visible:

[![WM320 Gimbal driver pitch board vXa bottom](P3X-photos/WM320-Gimbal-driver-pitch-boardvXa-btm.png)](P3X-photos/WM320-Gimbal-driver-pitch-boardvXa-btm.png)

# Schematics

No schematics available.
