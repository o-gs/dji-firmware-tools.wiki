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

The board contains all processing power of the Goggles, and all its radio interfaces.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01962.07 | The first version. |
| P01962.08 | The one typically found in retail products. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| K4 0101 S639 | 1 |  |  |  |
| 152D | 2 |  | SMD inductor |  |
| KL2 E3 | 1 |  |  |  |
| KL3 | 1 |  |  |  |
| W1A 3A | 1 | 3-pin SOT-23 | PMBT3904 NPN switching transistor | [description](https://www.nexperia.com/products/automotive-qualified-products-aec-q100-q101/automotive-bipolar-transistors/general-purpose-bipolar-transistors/switching-transistors-single-double/PMBT3904.html) |
| C3FGC | 1 | 4-lead 7x1.5 SMD | plastic covered metal case with quartz oscillator; Seiko Epson MC-146 series or its knock-off, exact model unknown | [description](https://www5.epsondevice.com/en/products/crystal_unit/mc146.html) |
| F051K86 GH21N CHN ST | 1 | 32-pad UFQFPN32 | STM32F051K8 ARM-based 32-bit MCU, 64KB Flash, 11 timers, ADC, DAC and communication interfaces, 2.0-3.6 V | [datasheet](https://www.st.com/resource/en/datasheet/dm00039193.pdf) |
| P26.0 D710 | 1 |  | Quartz oscillator |  |
| LF-6900E 6MG256C A632VV06 PJIL 1G34 DM54C32901012 | 1 | 256-ball csfBGA | Lattice LCMXO3L-6900E-6MG256C MachXO3LF FPGA with 6900 Look-Up Tables, 1.2 V supply, high speed grade | [datasheet](http://www.latticesemi.com/-/media/LatticeSemi/Documents/DataSheets/MachXO23/FPGA-DS-02032-2-4-MachXO3-Family-Data-Sheet.ashx?document_id=50121) |
| Leadcore LC1160 S2F2 0517 200 HAH347 | 1 |  | Power Management Unit and Audio codec, which meets LC1860 requirements |  |
| Leadcore LC1860C T2F2 1617 223 TPP232.00 ARM | 1 |  | Quad-core 1.5GHz ARM Cortex-A7 SoC with Mali-T628 GPU and LTE Cat 4 baseband modem |  |
| Micron 7GA98 JWB30 PG7C | 1 | 63-ball 11x9 VFBGA | Micron MT29TZZZ4D4BKERL-125  | [description](https://www.micron.com/products/multichip-packages/emmc-based-mcp/part-catalog/mt29tzzz4d4bkerl-125-w) |
| ACP ACPD4GD31D3 ED8L790KC | 1 |  | ACP IRIS411 LTE Cat 4 Transceiver, with I/Q samples and control messages exchanged on a DigRF v4 serial interface | [description](https://web.archive.org/web/20170430232639/http://www.newacp.ch/products/4g-mobile-broadband-transceivers) |
| Skyworks 77814-1 16591.11601 KX | 1 | 24-pad MCM | SKY77814-11 Power Amplifier Module for LTE and AXGP bands | [description](http://www.skyworksinc.com/Product/1801/SKY77814-11) |
| S 20 | 1 | 6-lead 1.5x1.5 QFN-33 | SKY13320-374LF: 0.1-6.0 GHz GaAs SPDT Switch | [description](http://www.skyworksinc.com/Product/613/SKY13320-374LF) |
| SY17241 | 1 |  | Coaxial antenna connector |  |
| 1268 EAF7 | 1 |  | Quartz oscillator |  |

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

Top of a P01962.08 board:

[![P1GS Main board v8 A top](P1GS-photos/P1GS-Main-boardv8a-top-mq.jpg)](P1GS-photos/P1GS-Main-boardv8a-top.png)

Bottom of the P01962.08 board:

[![P1GS Main board v8 A bottom](P1GS-photos/P1GS-Main-boardv8a-btm-mq.jpg)](P1GS-photos/P1GS-Main-boardv8a-btm.png)

# Schematics

No schematics available.
