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

Several versions of the board are known. Additinally, the board is very similar to [[IG800 Video Encoder board]].

| Marking               | Overview |
| --------------------- | ---------------------- |
| P00924.04 |  |
| P00924.05 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TI DaVinci DM365AAAROI 48PDCN0 61 644A AAR | 1 |  | Media Processor |  |
| 5DK77 D9PSK P6L7 | 2 |  | Micron RAM |  |
| 2JE12 NW362 6TTH | 1 |  | Micron NAND |  |
| ADV7650 66CZ-P #1507 3032805.1 CHINA | 1 |  | Analog Devices HDMI related chip |  |
| 51511 TI 5316? AJNT | 1 | QFN-8888 | Texas Instruments chip |  |
| PA 5TD/6LB | 2 |  |  |  |
| C ?? ?? | 1 |  | Atmel AT88/ATSHA204 |  |
| AEKF | 2 | 8-pin SOT23 | Maxim MAX3051EKA-T CAN Transceiver |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DM3xx, IS43DR?, MX30LF1G/MT29F1G? | [[m0800\|Firmware m0800]] | Live feed video encoding. |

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

Top of a P00924.04 board:

[![IG810 Video Encoder board v4 A top](LB-photos/IG810-Video-Encoder-boardv4a-top-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv4a-top.png)

Bottom of the P00924.04 board:

[![IG810 Video Encoder board v4 A bottom](LB-photos/IG810-Video-Encoder-boardv4a-btm-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv4a-btm.png)

Top of a P00924.05 board:

[![IG810 Video Encoder board v5 A top](LB-photos/IG810-Video-Encoder-boardv5a-top-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv5a-top.png)

Bottom of the P00924.05 board:

[![IG810 Video Encoder board v5 A bottom](LB-photos/IG810-Video-Encoder-boardv5a-btm-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv5a-btm.png)

# Schematics

No schematics available.
