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

The board conatains supplementary video encoder, used to prepare compressed video stream which is later sent to Remote Controller using Lightbridge technolongy.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| WM610_M43_DM368_v1 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| DM368ZCED 55A9DGW 570 GI | 1 | 338-ball 13x13 NFBGA / ZCE | TMS320DM365 Digital Media System-on-Chip; only on 4K boards | [description](http://www.ti.com/product/TMS320DM365) [datasheet](http://www.ti.com/lit/pdf/SPRS457) |
| ISSI 1511 IS43DR16640B-250BLI | 1 | 84-ball 8x12.5 TW-BGA | DDR2 SDRAM 64MB x16; used by DM368 | [datasheet](https://www.issi.com/WW/pdf/43-46DR81280B-16640B.pdf) |
| DAJ TI 51X DEX3 | 1 | 20-pin 3x3 WQFN-5555 | TI TPS650061RUKR 2.25MHz Step-Down Converter with Dual LDOs & SVS Power Management | [description](http://www.ti.com/product/TPS650061) |
| MXIC MX30LF1G | 1 | 63-ball 11x9 VFBGA | 3V SLC 1GBit NAND Flash memory; programming for DM368 | [description](http://www.macronix.com/en-us/products/NAND-Flash/SLC-NAND-Flash/Pages/spec.aspx?p=MX30LF1G18AC) |
| 5ME12 NW361 | 1 | 63-ball 11x9 VFBGA | Micron MT29F1G08ABAEAH4 NAND Flash, 1GBit; programming for DM368; is MX30LF1G replacement on some boards | [description](https://www.micron.com/parts/nand-flash/mass-storage/mt29f1g08abaeah4-aitx) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DM365, IS43DR, MX30LF1G/MT29F1G | [[m0800\|Firmware m0800]] | Prepares video for FPV transmission through Lightbridge. |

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

Top of a WM610_M43_DM368_v1 board:

[![WM610 X5 Camera Live View Encoder board v1 A top](WM610-photos/WM610_X5-Camera-Live-View-Encoder-boardv1a-top-mq.jpg)](WM610-photos/WM610_X5-Camera-Live-View-Encoder-boardv1a-top.png)

Bottom of the WM610_M43_DM368_v1 board:

[![WM610 X5 Camera Live View Encoder board v1 A bottom](WM610-photos/WM610_X5-Camera-Live-View-Encoder-boardv1a-btm-mq.jpg)](WM610-photos/WM610_X5-Camera-Live-View-Encoder-boardv1a-btm.png)

# Schematics

No schematics available.
