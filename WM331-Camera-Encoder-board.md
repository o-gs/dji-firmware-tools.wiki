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

Contains Ambarella pipeline - the SoC, its external RAM and Flash memory and power regulators.
This pipeline is responsible for receiving data from [[Camera Sensor|WM331 Camera Sensor board]]
and compressing it for SD-card storage. It also prepares another video stream, to be used for FPV.

# Variants

The known variants are listed below.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01904.03 | First version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Ambarella H1-A1-RH ??312 NE??????J 1N? H1S75 | 1 | BGA | Ultra HD 4K Camera SoC |  |
| 7XLID NQ283 YCD6 | 1 | | Micron NQ283 |  |
| AFVJ 611 | 1 | |  |  |
| WE245 TI 56K A9GV | 1 | 26-lead 6.3x4.3 PVQFN-N24 | SN74AVC8T245 8-Bit Dual-Supply Bus Transceiver With Configurable Voltage Translation and 3-State Outputs | [description](http://www.ti.com/product/SN74AVC8T245) |
| ?NA | 1 | |  |  |
| trig FAD | 1 | |  |  |
| 8B847 B9SR2 2YKU | 1 | | Micron B9SR2 |  |
| 8CB21 D9SR2 2PYS | 1 | | Micron D9SR2 |  |
| LZ | 1 | |  |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| H1S75 | [[m0100\|Firmware m0100]], [[m0101\|Firmware m0101]] | Takes care of video encoding and controls firmware update process. Controls SD card slot. Consists of loader (01) and application (00).  |

# External interfaces

The board contains one connector:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P01904.03 board:

[![WM331 Camera Encoder board v3 A top](WM331-photos/WM331-Camera-Encoder-boardv3a-top-mq.jpg)](WM331-photos/WM331-Camera-Encoder-boardv3a-top.png)

Bottom of the P01904.03 board:

[![WM331 Camera Encoder board v3 A bottom](WM331-photos/WM331-Camera-Encoder-boardv3a-btm-mq.jpg)](WM331-photos/WM331-Camera-Encoder-boardv3a-btm.png)

# Schematics

No schematics available.
