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

The board conatains high bandwidth video encoder used to compress video stream and save it on SD-card. Gimbal main controller is also on it.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01243.02 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Elpida B8132B3PB | 1 | 168-ball 12×12 FBGA | Embedded LPDDR2 SDRAM for Ambarella | [description](https://www.micron.com/parts/dram/mobile-ddr2-sdram/edb8132b3pb-1d-f) |
| Ambarella A9-A1-RH A1520 N8UWX-C ANM1N1 A9S75 | 1 | BGA | Ultra HD 4K Camera SoC | [brief](https://www.ambarella.com/uploads/docs/A9-product-brief.pdf) |
| MXIC X154009 MX30LF2G18AC-XKI 8C149000 | 1 | 63-ball 11x9 VFBGA | 3V SLC 2GBit NAND Flash memory; stores programming for A9S75 | [description](http://www.macronix.com/en-us/products/NAND-Flash/SLC-NAND-Flash/Pages/spec.aspx?p=MX30LF2G18AC) |
| 5HE12 NQ283 | 1 | 63-ball 11x9 VFBGA | Micron MT29F2G08ABAEAH4 NAND Flash; stores programming for A9S75; is MX30LF2G replacement on some boards | [description](https://www.micron.com/parts/nand-flash/mass-storage/mt29f2g08abaeah4-it) |
| ARM1 STM32 F427IIH6 HPADF VQ KOR HP 521 | 1 | 201-ball 10x10 UFBGA176+25 | ARM-based 32-bit MCU; for gimbal master control | [description](http://www.st.com/web/en/catalog/mmc/FM141/SC1169/SS1577/LN11) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| A9S75, EDB8132B, MX30LF2G/MT29F2G | [[m0100\|Firmware m0100]], [[m0101\|Firmware m0101]] | Takes care of video encoding and controls firmware update process. Controls SD card slot. Consists of loader (01) and application (00).  |
| STM32F427 | [[m0400\|Firmware m0400]] | Gimbal master control; provides gimbal arm micro-controllers with proper signals to ensure stabilization and responsiveness to user commands. |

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

Top of a P01243.02 board:

[![WM610 X5 Camera Hi-Res Encoder Gimbal Control board v2 A top](WM610-photos/WM610_X5-Camera-Hi-Res-Encoder-Gimbal-Control-boardv2a-top-mq.jpg)](WM610-photos/WM610_X5-Camera-Hi-Res-Encoder-Gimbal-Control-boardv2a-top.png)

Bottom of the P01243.02 board:

[![WM610 X5 Camera Hi-Res Encoder Gimbal Control board v2 A bottom](WM610-photos/WM610_X5-Camera-Hi-Res-Encoder-Gimbal-Control-boardv2a-btm-mq.jpg)](WM610-photos/WM610_X5-Camera-Hi-Res-Encoder-Gimbal-Control-boardv2a-btm.png)

# Schematics

No schematics available.
