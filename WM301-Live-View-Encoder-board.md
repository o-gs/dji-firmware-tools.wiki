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

The Live View encoder board is responsible for preparing digital video signal for live FPV feed. It encodes the video and sends the stream to WiFi board. It is part of the WiFi Module.

The board contains DM3xx series media processor which does the encoding and controls input and output lines. All other components on the board are just supplemental chips required by DM3xx to work.

# Variants

Known versions of the board are shown below.

| Marking               | Overview |
| --------------------- | ---------------------- |
| WM301_DM368_V1 |  |
| WM301_DM368_V2 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TI DM368ZCED |  |  | DM368 Media Processor |  |
| 30H22 D9LHT | 1 |  | MT47H64M16HR-25E 1Gbit DDR2-800; RAM from DM368 |  |
| TODO |  |  | NAND for DM3xx, MX30LF1G/MT29F1G? |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DM368, MT47H64M16, MX30LF1G/MT29F1G? | [[m0800\|Firmware m0800]] | Live feed video encoding. |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| WIFI_TX |  |
| WIFI_RX |  |
| UART0_TX |  |
| UART0_RX |  |
| GND |  |
| TV_OUT |  |
| 368_SDA |  |
| 368_SCL |  |
| 5V |  |
| DP |  |
| DM |  |
| UART1_TX |  |
| UART1_RX |  |
| 3V3 |  |
| BOOT | Bootloader mode |
| 12V |  |
| GND |  |

# Board view

Top of a WM301_DM368_V1 board:

[![WM301 Wifi FPV Encoder board v1 A top](P330-photos/WM301-Wifi-FPV-Encoder-boardv1a-top-mq.jpg)](P330-photos/WM301-Wifi-FPV-Encoder-boardv1a-top.png)

Bottom of the WM301_DM368_V1 board:

[![WM301 Wifi FPV Encoder board v1 A bottom](P330-photos/WM301-Wifi-FPV-Encoder-boardv1a-btm-mq.jpg)](P330-photos/WM301-Wifi-FPV-Encoder-boardv1a-btm.png)

Top of a WM301_DM368_V2 board:

[![WM301 Wifi FPV Encoder board v2 A top](P330-photos/WM301-Wifi-FPV-Encoder-boardv2a-top-mq.jpg)](P330-photos/WM301-Wifi-FPV-Encoder-boardv2a-top.png)

Bottom of the WM301_DM368_V2 board:

[![WM301 Wifi FPV Encoder board v2 A bottom](P330-photos/WM301-Wifi-FPV-Encoder-boardv2a-btm-mq.jpg)](P330-photos/WM301-Wifi-FPV-Encoder-boardv2a-btm.png)

# Schematics

No schematics available.
