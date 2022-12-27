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

The board stores most of computational power of the drone. It contains video encoder for both FPV and SD-card, but also video recognition for positioning (VPS) and gesture control. It also contains [transceiver](https://en.wikipedia.org/wiki/Transceiver) and high-frequency components.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P03067.03 | The first version. |
| P03067.04 |  |

Size of the board, measured at envelope (outermost points), is 112.6 x 49.2 mm.

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| H3 V10R02 1736 T04F69.00A-1 | 1 | FBGA | "Eagle", Custom ASIC based [Imagination Technologies](https://en.wikipedia.org/wiki/Imagination_Technologies) IP, Cortex-A7 CPU, PowerVR e5500 encoder, TrustZone |  |
| DRV8313 TI 781 AHQP G4 | 3 |  | 2.5A Three Phase Brushless DC Motor Driver (PWM Ctrl) | [description](http://www.ti.com/product/DRV8313) |
| SKhynix H5AN4G6NAFR UHC 740A NWMFU730XH1 | 2 |  | 4Gb CMOS Double Data Rate IV (DDR4) Synchronous DRAM | [datasheet](https://cdn.datasheetspdf.com/pdf-down/H/5/A/H5AN4G4NAFR-xxC-HynixSemiconductor.pdf) |
| 85743-11 614653S4 1725 MX Sky | 2 |  | Front-End Module, 5.5 to 5.925 GHz, 32 dB, WLAN, 24-Pin, LGA, 802.11ax  | [description](https://store.skyworksinc.com/products/detail/sky8574311-skyworks/605024/) |
| Atheros AR1021X-CL3D FU72929F 1729 CHINA | 1 | QFN | IEEE 802.11a/b/g/n 2.4 to 5.8GHz 2T2R WiFi SoC with internal PA and LNA | [related spec](https://datasheetspdf.com/pdf-file/1250040/NATER/AR1021X-ITM-UB20-S15PXX0000NV2/1) |
| TI 79C8D7I 65961B3D0 | 1 |  | Power Management Unit (PMU) for Processor |  |
| SEC 728 B041 KLMAG1JENB S5X9HMGKS | 1 | 153FBGA 11.5x13 | Samsung KLMAG1JENB-B041 eMMC 128Gbit, eMMC5.1 | [description](https://www.samsung.com/semiconductor/estorage/emmc/KLMAG1JENB-B041/) |
| CAXMHY | 1 |  |  |  |
| DF8 | 1 |  |  |  |
| Atmel ATSAME70N10 3N 1735C A AFN4KA ARM | 1 |  | ARM Cortex-M7 CPU; up to 300MHz, 16Kb ICache and DCache with ECC, Single- and double-precision FPU, Memory Protection Unit, DSP and Thumb-2 Instructions | [description](https://www.microchip.com/wwwproducts/en/ATSAME70Q21) |
| 85331-11 293042.1 1737 MX Sky | 2 |  | Front-End Module, 2.4 GHz High-Power 802.11ax WLAN | [description](https://www.skyworksinc.com/en/Products/Front-end-Modules/SKY85331-11) |
| SKhynix H5AN4G6NAFR UHC 743A NWMFU986AH | 2 |  | 4Gb CMOS Double Data Rate IV (DDR4) Synchronous DRAM | [datasheet](https://cdn.datasheetspdf.com/pdf-down/H/5/A/H5AN4G4NAFR-xxC-HynixSemiconductor.pdf) |
| VE J | 3 |  |  |  |
| 4R 79 | 1 |  |  |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| H3 Eagle | [[m0801\|Firmware m0801]] |  |
| ATSAME70N |  |  |
| AR1021X |  |  |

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

Top of a P03067.03 board:

[![WM230 Main Core Processor board v3 A top](WM230-photos/WM230-Main-Core-Processor-boardv3a-top-mq.jpg)](WM230-photos/WM230-Main-Core-Processor-boardv3a-top.png)

Bottom of the P03067.03 board:

[![WM230 Main Core Processor board v3 A bottom](WM230-photos/WM230-Main-Core-Processor-boardv3a-btm-mq.jpg)](WM230-photos/WM230-Main-Core-Processor-boardv3a-btm.png)

Top of a P03067.04 board:

[![WM230 Main Core Processor board v4 A top](WM230-photos/WM230-Main-Core-Processor-boardv4a-top-mq.jpg)](WM230-photos/WM230-Main-Core-Processor-boardv4a-top.png)

Bottom of the P03067.04 board:

[![WM230 Main Core Processor board v4 A bottom](WM230-photos/WM230-Main-Core-Processor-boardv4a-btm-mq.jpg)](WM230-photos/WM230-Main-Core-Processor-boardv4a-btm.png)

Top of another P03067.04 board:

[![WM230 Main Core Processor board v4 B top](WM230-photos/WM230-Main-Core-Processor-boardv4b-top-mq.jpg)](WM230-photos/WM230-Main-Core-Processor-boardv4b-top.png)

Bottom of the P03067.04 board:

[![WM230 Main Core Processor board v4 B bottom](WM230-photos/WM230-Main-Core-Processor-boardv4b-btm-mq.jpg)](WM230-photos/WM230-Main-Core-Processor-boardv4b-btm.png)

# Schematics

No schematics available.
