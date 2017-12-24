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

The 3D Compass module provides orientation data to the Flight Controller. It is crucial for Course Lock (headless) mode, but also takes part in stabilization in other modes. It is placed within landing gear because it needs to be separated from EM interference caused by large currents drawn from battery and sent to motors.

# Variants

Only one version of the module is known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01144.01 | The first version. |
| P01144.02 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| HMC5883L | 1 |  | Honeywell 3-Axis Digital Compass IC | [datasheet](https://media.digikey.com/PDF/Data%20Sheets/Honeywell%20PDFs/HMC5883L.pdf) |

# Programming

No programmable components exist on the compass board.

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| 5-pin connector | Only 4 pins used; soldered [ribbon cable](https://en.wikipedia.org/wiki/Ribbon_cable) to the ESC Center Board. |

# Service interfaces

No service pads exist on this board.

# Board view

Top of a P01144.01 board from P3X:

[![P3X Compass board v1 top](P3X-photos/P3X-Compass-boardv1-top-mq.jpg)](P3X-photos/P3X-Compass-boardv1-top.png)

Bottom of the P01144.01 board:

[![P3X Compass board v1 bottom](P3X-photos/P3X-Compass-boardv1-btm-mq.jpg)](P3X-photos/P3X-Compass-boardv1-btm.png)

Top of a P01144.02 board from P3C:

[![P3C Compass board v2 top](P3C-photos/P3C-Compass-boardv2a-top-mq.jpg)](P3C-photos/P3C-Compass-boardv2a-top.png)

Bottom of the P01144.02 board:

[![P3C Compass board v2 bottom](P3C-photos/P3C-Compass-boardv2a-btm-mq.jpg)](P3C-photos/P3C-Compass-boardv2a-btm.png)

# Schematics

The following schematics were made by enthusiasts:
* [Phantom 3 Pro Overview (simplified schematic) - KiCad/PDF](https://github.com/mefistotelis/dji-hardware-schematics/blob/master/phantom_3_pro_overview/phantom_3_pro_overview.pdf)
