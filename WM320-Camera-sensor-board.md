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

The Camera sensor board contains a 12MPx CMOS sensor.

# Variants

The known variants have only minor differences.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01088.04 |  |
| P01088.06 |  |
| P01088.07 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Sony EXMOR 1/2.3” | 1 | 1/2.3” | Camera sensor; Effective pixels: 12.4M, total pixels: 12.76M. The model is most likely IMX078CQK. |  |
| VUBI TI 53 | 1 | 16-lead 3x3 QFN-4444 | Texas Instruments TLV62130RGTR 3V to 17V 3A Step-Down Converter | [description](http://www.ti.com/product/TLV62130)|
| BZN TI P 4910 | 1 | 12-lead 3x3 QFN-4242 |  |  |
| M160A 1511I 549AF | 1 | 16-lead 3x3 QFN-5353 | InvenSense accelerometer/gyroscope device (clone?) |  |
| R18 | 1 | 5-pin SOT-23 |  |  |
| RC43 | 1 | 5-pin SOT-23 |  |  |
| H138 | 1 | 5-pin SOT-23 |  |  |
| TCR | 1 | 6-pin UQFN-33 |  |  |

# Programming

No programmable components exist on the board.

# External interfaces

The board contains one connector:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 61-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector for sensor output transmission to the Gimbal top board. |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| VDD12 |  |
| 3V6 |  |
| GND |  |
| MPU_SCK |  |
| SDA_MPU |  |
| CS_MPU |  |
| VDD18 | 1.8V power for CMOS image sensor. |
| INCK |  |
| 3V3MPU |  |
| GND |  |
| GND_E |  |
| 15V |  |
| GND |  |

# Board view

Top of the v4 board:

[![WM320 Camera sensor board v4 top](P3X-photos/WM320-Camera-sensor-boardv4-top-mq.jpg)](P3X-photos/WM320-Camera-sensor-boardv4-top.png)

Bottom of the v4 board:

[![WM320 Camera sensor board v4 bottom](P3X-photos/WM320-Camera-sensor-boardv4-btm-mq.jpg)](P3X-photos/WM320-Camera-sensor-boardv4-btm.png)

Top of the v6 board:

[![WM320 Camera sensor board v6 top](P3X-photos/WM320-Camera-sensor-boardv6-top-mq.jpg)](P3X-photos/WM320-Camera-sensor-boardv6-top.png)

Bottom of the v6 board:

[![WM320 Camera sensor board v6 bottom](P3X-photos/WM320-Camera-sensor-boardv6-btm-mq.jpg)](P3X-photos/WM320-Camera-sensor-boardv6-btm.png)

Top of the v7 board:

[![WM320 Camera sensor board v7 top](P3X-photos/WM320-Camera-sensor-boardv7-top-mq.jpg)](P3X-photos/WM320-Camera-sensor-boardv7-top.png)

Bottom of the v7 board:

[![WM320 Camera sensor board v7 bottom](P3X-photos/WM320-Camera-sensor-boardv7-btm-mq.jpg)](P3X-photos/WM320-Camera-sensor-boardv7-btm.png)

# Schematics

The following schematics were made by enthusiasts:
* [Phantom 3 Pro Overview (simplified schematic) - KiCad/PDF](https://github.com/mefistotelis/dji-hardware-schematics/blob/master/phantom_3_pro_overview/phantom_3_pro_overview.pdf)
