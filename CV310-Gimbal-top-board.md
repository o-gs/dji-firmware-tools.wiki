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

The top gimbal board is responsible for video processing and encoding for SD-card output. Downscaled video stream is provided at a connector, to allow FPV. The board also controls the gimbal, and contains yaw motor driver. Drivers for two remaining gimbal motors are placed on separate boards. The board allows firmware update via SD-card slot, but only Ambarella firmware is updated that way.

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| GIMBAL_CAMERA_PLUS V2 |  |
| GIMBAL_CAMERA_PLUS V3 |  |
| CV310_CAMERA_GIMBAL_BOARD V4 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TODO | 1 |  |  |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| A5M, EDB8132B?, MX30LF2G/MT29F2G? | [[m0100\|Firmware m0100]], [[m0101\|Firmware m0101]] | Takes care of driving CMOS sensor and does high resolution video encoding. Controls SD card slot. Consists of loader (01) and application (00). Looks very similar to [[FC200 video pipeline\|FC200 SD Encoder board]]. |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |
| micro-USB connector |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a GIMBAL_CAMERA_PLUS V2 board:

[![CV310 Gimbal top board v2 top](P330-photos/CV310-Gimbal-top-boardv2a-top-mq.jpg)](P330-photos/CV310-Gimbal-top-boardv2a-top.png)

Bottom of the GIMBAL_CAMERA_PLUS V2 board:

[![CV310 Gimbal top board v2 bottom](P330-photos/CV310-Gimbal-top-boardv2a-btm-mq.jpg)](P330-photos/CV310-Gimbal-top-boardv2a-btm.png)

Top of a GIMBAL_CAMERA_PLUS V3 board:

[![CV310 Gimbal top board v3 top](P330-photos/CV310-Gimbal-top-boardv3a-top-mq.jpg)](P330-photos/CV310-Gimbal-top-boardv3a-top.png)

Bottom of the GIMBAL_CAMERA_PLUS V3 board:

[![CV310 Gimbal top board v3 bottom](P330-photos/CV310-Gimbal-top-boardv3a-btm-mq.jpg)](P330-photos/CV310-Gimbal-top-boardv3a-btm.png)

Top of a CV310_CAMERA_GIMBAL_BOARD V4 board:

[![CV310 Gimbal top board v4 top](P330-photos/CV310-Gimbal-top-boardv4a-top-mq.jpg)](P330-photos/CV310-Gimbal-top-boardv4a-top.png)

Bottom of the CV310_CAMERA_GIMBAL_BOARD V4 board:

[![CV310 Gimbal top board v4 bottom](P330-photos/CV310-Gimbal-top-boardv4a-btm-mq.jpg)](P330-photos/CV310-Gimbal-top-boardv4a-btm.png)

# Schematics

Some schematics were made by enthusiasts; links are TODO.
