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

The board stores most of computational power of the drone. It contains video encoder for both FPV and SD-card, but also video recognition for positioning (VPS) and gesture control. It also contains [transceiver](https://en.wikipedia.org/wiki/Transceiver) and high-frequency components which make up Ocusync radio channel.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P02965.08 | The first version. |

Size of the board, measured at envelope (outermost points), is 118.0 x 51.8 mm.

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| H3 V10R03 1804 T0YC30 00A-1 | 1 | FBGA | H3 "Eagle", Custom ASIC based on [Imagination Technologies](https://en.wikipedia.org/wiki/Imagination_Technologies) IP, Cortex-A7 CPU, PowerVR e5500 encoder, TrustZone with CryptoCell |  |
| Leadcore LC1860C T2F20518 423 TOWF35.00 ARM | 1 | 579-ball 13x13mm BGA | Quad-core 1.5GHz ARM Cortex-A7 SoC with Mali-T622 GPU and LTE Cat 4 baseband modem |  |
| Leadcore LC1160 S2F2 0918 200 HEE663 | 1 |  | Power Management Unit and Audio codec, which meets LC1860 requirements |  |
| Micron 8GA98 JWB30 9JPY | 1 | 63-ball 11x9 VFBGA | Micron MT29TZZZ4D4BKERL-125  | [description](https://www.micron.com/products/multichip-packages/emmc-based-mcp/part-catalog/mt29tzzz4d4bkerl-125-w) |
| SEC 807 B041 KLMAG1JETD | 1 | 153FBGA 11.5x13 | Samsung KLMAG1JETD-B041 eMMC 128Gbit, eMMC5.1 JEDEC Standard support | [description](https://www.samsung.com/semiconductor/estorage/emmc/KLMAG1JETD-B041/) [datasheet](https://datasheetspdf.com/pdf/1299741/Samsung/KLMAG1JETD-B041/1) |
| ACTIVE 8846QM JI 162 | 1 |  | Active-Semi Advanced PMIC for Multi-Core Application Processors | [description](https://www.qorvo.com/products/p/ACT8846) |
| ACP ACPD4GD31D3 EDEG977KC | 1 | 169-ball FBGA | ACP IRIS411 LTE Cat 4 Transceiver, with I/Q samples and control messages exchanged on a DigRF v4 serial interface; acts as RF front-end for LC1860C | [description](https://web.archive.org/web/20170430232639/http://www.newacp.ch/products/4g-mobile-broadband-transceivers) |
| JBO | 1 | 10-pad UQFN-4141 | TI TS5A23157RSER Dual 10Ohm SPDT Analog Switch | [datasheet](https://www.ti.com/lit/ds/symlink/ts5a23157.pdf) |
| SKY 3330 | 2 | QFN-12L  2x2| SKY13330 Single-Pole, Double-Throw (SPDT) RF switch | [description](https://www.skyworksinc.com/en/Products/switches/SKY13330-397LF) [datasheet](https://www.skyworksinc.com/-/media/SkyWorks/Documents/Products/601-700/SKY13330_397LF_201407E.pdf) |
| 78X / 78N | 2 |  |  |  |
| iE1000 D0 N1XV03.00 1810 TAIWAN | 2 |  | 5.8GHz RF Amp (both PA and LNA) |  |
| 85408-11 3033D34.1 1703 MX | 2 |  | SKY85408-11 High-Power (+23dBm) 5GHz Ultra-Linear WLAN Power Amplifier with Integrated Power Detector | [description](https://www.skyworksinc.com/Products/Amplifiers/SKY85408-11) [datasheet](https://www.skyworksinc.com/-/media/B6247D7B6F84425692F8E6CE27D58A60.pdf) |
| S 70 | 1 | 6-pin MLPD-6L | SKY HF SPDT or DPDT Switch; exact model unknown |  |
| 2R2 | 1 |  | Inductor |  |
| 2.2 | 3 |  | Inductor |  |
| 5436 TI 6? A28 | 1 |  |  |  |
| FTRA 6024 M007001 8113J | 1 | QFN-8888 |  |  |
| TI 84C0D31 LP8754k2C2 | 1 |  | Multiphase 6-Core Step-Down Converter | [description](https://www.ti.com/product/LP8754) |
| NK8J JDG / NXAI JDG | 2 |  |  |  |
| AFBJ | 1 |  |  |  |
| K7K C3 | 1 |  |  |  |
| B 70 | 1 |  |  |  |
| ADJRJA | 1 |  |  |  |
| CES | 2 |  |  |  |
| LF-2100E 5MG256C A817VV05 PHIL 1819 DL54C4920301A9 | 1 | 256-ball csfBGA | Lattice LCMXO3L-2100E-5MG256C MachXO3LF FPGA with 2100 Look-Up Tables, 1.2 V supply, slow speed grade | [datasheet](http://www.latticesemi.com/-/media/LatticeSemi/Documents/DataSheets/MachXO23/FPGA-DS-02032-2-4-MachXO3-Family-Data-Sheet.ashx?document_id=50121) |
| XDPV 1C | 1 |  |  |  |
| 2555 TI 60 | 1 |  |  |  |
| GL850H ONA0111 7380021 | 1 | 64-Pin LQFP | Genesys Logic GL850, USB 2.0 4-port HUB Controller | [description](https://web.archive.org/web/20040604102707/http://www.genesyslogic.com/econtents/product02.asp?minicidx=5&lastcidx=11&SN=56) |
| 12.000 826 | 1 |  | Quartz oscillator |  |
| 54335A TI 811 CC85 | 1 | 10-pad VSON-55 3x3 | TPS54335A 4.5V to 28V Input, 3A, Synchronous, Step-Down Converter with Eco-mode | [description](https://www.ti.com/product/TPS54335A) |
| 974 QK | 1 |  |  | Barely readable |
| AN320 D 81 | 1 |  | Quartz oscillator in radio section |  |
| EAWA | 1 |  |  |  |
| CN5 | 1 |  |  |  |
| V5' | 1 |  |  |  |
| LM965 | 1 |  | Barely readable |  |
| 1D011H TI 758 | 1 |  |Barely readable   |  |
| 50-pin FPC L/R CON "9s- F" | 2 | 50-pin 12.6x2.2 | LANRUISI 2x25pin female connector, 0.4 mm pitch; "F" written on back; Flexible Printed Circuit Connectors, first for rear sensors, second for GPS |  |
| 24-pin FPC TOP M/R CON "CON 4/16" | 2 | 24-pin | Flexible Printed Circuit Connectors, for two down-facing cameras |  |
| 40-pin FPC RIGHT BTM CON "HRS J" | 1 | 40-pin | Hirose 2x20pin female connector; Flexible Printed Circuit Connector, for gimbal with camera |  |
| 40-pin FPC MID BTM CON | 1 | 40-pin 10.6x2.2 | LANRUISI 2x20pin female connector, 0.4 mm pitch; Flexible Printed Circuit Connectors, for SD-card, USB, bottom lights and IR sensor |  |
| 34-pin FPC BTM RIGHT CON "8x F" | 1 | 34-pin 9.4x2.2 | LANRUISI 2x17pin female connector, 0.4 mm pitch; "8x" written on top, "F" on back; Flexible Printed Circuit Connector, for ESC and power board |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| LC1860C | [[m0901\|Firmware m0901]] | Radio communication and control of intelligent flight functions. |
| H3 Eagle | [[m0801\|Firmware m0801]] | Video encoding, vision system and flight control. |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| 50-pin FPC L CON | Inter-board connection to rear sensors module |  |
| 50-pin FPC R CON | Inter-board connection to GPS Module board |  |
| 24-pin FPC TOP M CON | Connection to rear down-facing camera |  |
| 24-pin FPC TOP R CON | Connection to front down-facing camera |  |
| 40-pin FPC RIGHT BTM CON | Inter-board connection to gimbal with camera |  |
| 40-pin FPC MID BTM CON | Inter-board connection to bottom board with SD-card, USB, bottom lights and IR sensor |  |
| 34-pin FPC BTM RIGHT CON | Inter-board connection to ESC and power board |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO  |  |

# Board view

Top of a P02965.08 board:

[![WM240 Encoder VPS and Tcx board v8 A top](WM240-photos/WM240-Encoder-VPS-and-Tcx-boardv8a-top-mq.jpg)](WM240-photos/WM240-Encoder-VPS-and-Tcx-boardv8a-top.png)

Bottom of the P02965.08 board:

[![WM240 Encoder VPS and Tcx board v8 A bottom](WM240-photos/WM240-Encoder-VPS-and-Tcx-boardv8a-btm-mq.jpg)](WM240-photos/WM240-Encoder-VPS-and-Tcx-boardv8a-btm.png)

# Schematics

No schematics available.
