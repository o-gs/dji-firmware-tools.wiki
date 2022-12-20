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

The Air Side Video Encoder board does real-time digital video stream compression for radio transfer. That stream can then be decoded and viewed on Ground Side.

# Variants

Known versions of the board are listed below. Additionally, the board is very similar to [[IG800 Video Encoder board]].

| Marking               | Overview |
| --------------------- | ---------------------- |
| P00303.02 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| ADV7650 66C2-P #5116 | 1 |  | Analog Devices HDMI decoder chip |  |
| TI DM368ZCED ? 570 | 1 |  | Media Processor |  |
| ISSI 1519 IS43DR160408 ??SDRLI K003 |  |  | RAM |  |
| Micron ???? NW3?? |  |  | NAND; barely readable, NW362 or NW351 |  |
| C ?? ?? | 1 |  | Atmel AT88/ATSHA204 |  |
| 5151? TI ????? | 1 | QFN-8888 | Texas Instruments TVP5151 Ultralow-Power NTSC/PAL/SECAM Video Decoder; 9-Bit Analog-to-Digital Converter | [description](https://www.ti.com/product/TVP5151) |
| PA 6LB/67A | 1 | 3x3 UDFN/WSON | Mini Linear Regultor; part used is DI&nbsp;AP7361ADJ, but it could also be TI&nbsp;TPS7A16 | [DI&nbsp;datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) [TI&nbsp;description](http://www.ti.com/product/TPS7A16) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DM368, IS43DR?, MX30LF1G/MT29F1G? | [[m0800\|Firmware m0800]] | Live feed video encoding. |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO  |  |

# Board view

Top of a P00303.02 board:

[![M100 N1 Video Encoder board v2 A top](M100-photos/M100-N1-Video-Encoder-boardv2a-top-mq.jpg)](M100-photos/M100-N1-Video-Encoder-boardv2a-top.png)

Bottom of the P00303.02 board:

[![M100 N1 Video Encoder board v2 A bottom](M100-photos/M100-N1-Video-Encoder-boardv2a-btm-mq.jpg)](M100-photos/M100-N1-Video-Encoder-boardv2a-btm.png)

# Schematics

No schematics available.
