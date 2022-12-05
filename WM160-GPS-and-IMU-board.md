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

The GPS module provides the Flight Controller with current [GNSS](https://en.wikipedia.org/wiki/GNSS) coordinates, while IMU and barometer are used to measure movement in space and height above starting point.

The GPS [Patch Antenna](https://en.wikipedia.org/wiki/Patch_antenna) usually has factory cut-ins to improve impedance match. One corner of the antenna is also cut, to widen bandwidth. The antenna is excited through a coaxial line, from other side of the board.

The IMU chip is protected by silicone coating; this also eliminates any self-vibrations making the readings more stable.

The barometer chip is covered by a sponge which acts as a filter, removing sudden spikes in pressure readings.

# Variants

There are multiple versions of the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP001325.05 | First known version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| u-blox M8030-KT 83000A 05761033 1925A3 | 1 |  |  |  |
| NAP2002 X61926f | 1 |  | Quartz oscillator |  |
| ?.ZQ | 1 |  |  |  |
| In Yg | 1 |  |  |  |
| ANT | 1 |  | Ceramic patch antenna for GNSS band |  |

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

Top of a PP001325.05 board with IMU chip visible:

[![GPS and IMU board v5 A top](WM160-photos/WM160-GPS-IMU-boardv5a-top-mq.jpg)](WM160-photos/WM160-GPS-IMU-boardv5a-top.png)

Top of another PP001325.05 board:

[![GPS and IMU board v5 B top](WM160-photos/WM160-GPS-IMU-boardv5b-top-mq.jpg)](WM160-photos/WM160-GPS-IMU-boardv5b-top.png)

Bottom of the PP001325.05 board:

[![GPS and IMU board v5 B btm](WM160-photos/WM160-GPS-IMU-boardv5b-btm-mq.jpg)](WM160-photos/WM160-GPS-IMU-boardv5b-btm.png)

Top of a clean PCB from PP001325.0X board:

[![GPS and IMU board v5 C top](WM160-photos/WM160-GPS-IMU-boardv5c-top-mq.jpg)](WM160-photos/WM160-GPS-IMU-boardv5c-top.png)

Bottom of the clean PCB from PP001325.0X board:

[![GPS and IMU board v5 C btm](WM160-photos/WM160-GPS-IMU-boardv5c-btm-mq.jpg)](WM160-photos/WM160-GPS-IMU-boardv5c-btm.png)

# Schematics

No schematics available.
