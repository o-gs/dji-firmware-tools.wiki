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

The board contains all processing units of Mavic Mini. It contains Flight Controller, but also sensors processing and VPS, plus the main video and FPV pipeline, and radio transceiver.

# Variants

Each version of the board has capability of soldering two RF last stage amplifier paths - one is used for CE compliant zones, another for FCC.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP001324.05 | The first version. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| MIMXRT1061 DVL6A 0N00X CTAB1912K | 1 | LFBGA196 | i.MX RT1060 Crossover Processor with Arm Cortex-M7 core | [description](https://www.nxp.com/part/MIMXRT1061DVL6A) |
| winbond 25Q16JVX0 1918 | 1 |  | 16M-bit Serial Flash Memory with uniform 4KB sectors and Dual/Quad SPI | [description](https://www.winbond.com/hq/product/code-storage-flash-memory/serial-nor-flash/index.html?__locale=en&partNo=W25Q16JV) [datasheet](https://www.winbond.com/resource-files/w25q16jv%20spi%20revh%2004082019%20plus.pdf) |
| Ambarella H22-A0-RH A1907 S7Y69-2NX 1R1 H22A35 | 1 | BGA |  Ambarella H22 SoC for consumer applications; integrates image sensor pipeline (ISP), H.265 (HEVC) and H.264 (AVC) encoders, and a Quad core ARM Cortex-A53 CPU | [description](https://3vpstm1hc6e52739x31131p2-wpengine.netdna-ssl.com/wp-content/uploads/H22-Product-Brief.pdf) |
| Atheros AR1021X-CL3D FK915KXL 1915 Taiwan | 1 |  |  |  |
| BD 26700A TI 938 A2E1 | 1 |  |  |  |
| ACTIVE 8846QM C71R1 | 1 |  |  |  |
| 1933KLE ZN4481 CHINA TC58NVG1S3H EA15 | 1 |  |  |  |
| 213 GAA | 1 |  |  |  |
| 1A x89 | 1 |  |  |  |
| .17 | 1 |  |  |  |
| 25R4 | 1 |  |  |  |
| BN40.0 D916 | 1 |  | Quartz Oscillator |  |
| T240 MdBD | 1 |  | Quartz Oscillator |  |
| 2R2 | 1 |  | Inductor for Buck Converter |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| TODO |  |  |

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

Top of a PP001324.05 board, CE compliant version:

[![WM160 Main Processing Core board v5 A top](WM160-photos/WM160-Main-Processing-Core-boardv5a-top-mq.jpg)](WM160-photos/WM160-Main-Processing-Core-boardv5a-top.png)

Bottom of the PP001324.05 board:

[![WM160 Main Processing Core board v5 A bottom](WM160-photos/WM160-Main-Processing-Core-boardv5a-btm-mq.jpg)](WM160-photos/WM160-Main-Processing-Core-boardv5a-btm.png)

Top of another PP001324.05 board, CE compliant version:

[![WM160 Main Processing Core board v5 B top](WM160-photos/WM160-Main-Processing-Core-boardv5b-top-mq.jpg)](WM160-photos/WM160-Main-Processing-Core-boardv5b-top.png)

Bottom of the PP001324.05 board:

[![WM160 Main Processing Core board v5 B bottom](WM160-photos/WM160-Main-Processing-Core-boardv5b-btm-mq.jpg)](WM160-photos/WM160-Main-Processing-Core-boardv5b-btm.png)

# Schematics

No schematics available.
