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

The GL358 radio controller uses one board for all control signals flow and video processing. The board is responsible of reading state of control sticks and switches, doing proper ADC conversion, then preparing the control signal for transmission. It also receives the video signal and telemetry from the drone and transcodes it. Radio frequency components are separated on their own boards for reduced interference.

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01129.05 |  |

# Parts

## Version P01129.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| 510FH9U LMV61 4MT |  |  |  |  |
| STM32F072CBU6 GH260 8U CHN 508 A7 |  |  |  |  |
| SBV TI 4CF S3M |  |  |  |  |
| PAP TI A8 Z60W |  |  |  |  |
| 9016CS3 AD3R6M |  |  |  |  |

# Programming

TODO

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

Top of a P01129.05 board:

[![GL358wA Main board v5 A top](P3C-photos/GL358wA-Main-boardv5a-top-mq.jpg)](P3C-photos/GL358wA-Main-boardv5a-top.png)

Bottom of the P01129.05 board:

[![GL358wA Main board v5 A bottom](P3C-photos/GL358wA-Main-boardv5a-btm-mq.jpg)](P3C-photos/GL358wA-Main-boardv5a-btm.png)

Top of a second P01129.05 board:

[![GL358wA Main board v5 B top](P3C-photos/GL358wA-Main-boardv5b-top-mq.jpg)](P3C-photos/GL358wA-Main-boardv5b-top.png)

# Schematics

No schematics available.
