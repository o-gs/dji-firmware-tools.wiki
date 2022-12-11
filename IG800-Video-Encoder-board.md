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

Known versions of the board are listed below. Additinally, the board is very similar to [[IG810 Video Encoder board]].

| Marking               | Overview |
| --------------------- | ---------------------- |
| IG800_AP_V? |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TODO |  |  |  |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DM3xx, IS43DR?, MX30LF1G/MT29F1G? | [[m0800\|Firmware m0800]] | Live feed video encoding. |
| STM32F1xx | [[m0900\|Firmware m0900]] | Lightbridge MCU; configures and drives FPGA and transceiver. |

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

Top of a IG800_AP_V? board:

[![IG800 Video Encoder board v1 A top](LB-photos/IG800-Video-Encoder-boardv1a-top-mq.jpg)](LB-photos/IG800-Video-Encoder-boardv1a-top.png)

Bottom of the IG800_AP_V? board:

[![IG800 Video Encoder board v1 A bottom](LB-photos/IG800-Video-Encoder-boardv1a-btm-mq.jpg)](LB-photos/IG800-Video-Encoder-boardv1a-btm.png)

Bottom of another IG800_AP_V? board, with a few service pads named:

[![IG800 Video Encoder board v1 B bottom](LB-photos/IG800-Video-Encoder-boardv1b-btm-mq.jpg)](LB-photos/IG800-Video-Encoder-boardv1b-btm.png)

# Schematics

No schematics available.
