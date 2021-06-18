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

The board stores most of computational power of the drone. It contains video encoder for both FPV and SD-card, but also video recognition for positioning (VPS) and gesture control. It also contains [transciever](https://en.wikipedia.org/wiki/Transceiver) and high-frequency components.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP002283.01 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| W1A 06 | 1 | 3-pin SOT-23 | PMBT3904 NPN switching transistor | [description](https://www.nexperia.com/products/automotive-qualified-products-aec-q100-q101/automotive-bipolar-transistors/general-purpose-bipolar-transistors/switching-transistors-single-double/PMBT3904.html) |
| 1A w89 | 1 | 6-pin DFN-33 |  |  |
| 4200 | 1 | 6-pin SOT |  |  |
| R100 | 1 |  | SMD Resistor |  |
| IE1000 N40G66.00 2044 | 2 |  | ESC |  |
| Micron 0XB77 D9WRB IRTI | 1 |  | Micron MT53E256M32D2DS-053 WT:B 8Gb LPDDR4-3733 | [description](https://www.micron.com/products/dram/lpdram/part-catalog/mt53e256m32d2ds-053-wt) |
| ACTIVE 8846QM J02CHL | 1 |  | Active-Semi Advanced PMIC for Multi-Core Application Processors | [description](https://www.qorvo.com/products/p/ACT8846) |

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

Top of a PP002283.01 board:

[![WM232 Main Core Processor board v1 A top](WM232-photos/WM232-Main-Core-Processor-boardv1a-top-mq.jpg)](WM232-photos/WM232-Main-Core-Processor-boardv1a-top.png)

Bottom of the PP002283.01 board:

[![WM232 Main Core Processor board v1 A bottom](WM232-photos/WM232-Main-Core-Processor-boardv1a-btm-mq.jpg)](WM232-photos/WM232-Main-Core-Processor-boardv1a-btm.png)

# Schematics

No schematics available.
