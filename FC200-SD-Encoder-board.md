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

The SD Encoder board reads pixel data from [CMOS sensor](https://en.wikipedia.org/wiki/Active_pixel_sensor) and encodes the video for SD-card storage. It also provides a secondary video channel which is later used for live feed.

The board contains Ambarella video processor SoC, very popular in various Action Cameras. Ambarella controls the sensor input, SD-card output and secondary video feed output. All other components on the board are supplemental, required by Ambarella.

# Variants

Several versions of the board are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P00037.V4 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Ambarella A5M |  |  | CMOS sensor driver and video encoder for SD-card storage |  |
| TODO |  |  | RAM, EDB8132B? |  |
| TODO |  |  | NAND, MX30LF2G/MT29F2G? |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| A5M, EDB8132B?, MX30LF2G/MT29F2G? | [[m0100\|Firmware m0100]], [[m0101\|Firmware m0101]] | Takes care of driving CMOS sensor and does high resolution video encoding. Controls SD card slot. Consists of loader (01) and application (00).  |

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

Top of an P00037.V4 board:

[![FC200 SD Encoder board v4 A top](P330-photos/FC200-SD-Encoder-boardv1a-top-mq.jpg)](P330-photos/FC200-SD-Encoder-boardv1a-top.png)

Bottom of the P00037.V4 board:

[![FC200 SD Encoder board v4 A bottom](P330-photos/FC200-SD-Encoder-boardv1a-btm-mq.jpg)](P330-photos/FC200-SD-Encoder-boardv1a-btm.png)

Top of another P00037.V4 board:

[![FC200 SD Encoder board v4 B top](P330-photos/FC200-SD-Encoder-boardv1b-top-mq.jpg)](P330-photos/FC200-SD-Encoder-boardv1b-top.png)

Bottom of the P00037.V4 board:

[![FC200 SD Encoder board v4 B bottom](P330-photos/FC200-SD-Encoder-boardv1b-btm-mq.jpg)](P330-photos/FC200-SD-Encoder-boardv1b-btm.png)

# Schematics

No schematics available.
