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

The Camera encoder board in P3C is connected to [[sensor board|WM321 Camera sensor board]]. It contains a video encoder chipset which processes two video streams: one allows writing the video and photos to a SD card, and second is sent to [[gimbal top board|WM321 Gimbal top board]] for wireless FPV transmission.

# Variants

The known variants are listed below.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01246.01 | First version. |
| P01426.03 | Minor changes only. |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Ambarella A9-A1-RH A1502 X1502-AN1 1R1 A9S15 | 1 | BGA | Ultra HD 4K Camera SoC | [datasheet](https://www.ambarella.com/uploads/docs/A9-product-brief.pdf) |
| Elpida B8132B3PB-1D-F 1508RR41100 | 1 | 168-ball 12×12 FBGA | Embedded LPDDR2 SDRAM for Ambarella | [description](https://www.micron.com/parts/dram/mobile-ddr2-sdram/edb8132b3pb-1d-f) |
| MXIC B171009 MX30LF2G18AC-XKI 8D366002 | 1 | 63-ball 11x9 VFBGA | 3V SLC NAND Flash memory | [description](http://www.macronix.com/en-us/products/NAND-Flash/SLC-NAND-Flash/Pages/spec.aspx?p=MX30LF2G18AC) |
| 5GE12 NQ283 | 1 | 63-ball 11x9 VFBGA | Micron MT29F2G08ABAEAH4 NAND Flash; MX30LF replacement on some boards | [description](https://www.micron.com/parts/nand-flash/mass-storage/mt29f2g08abaeah4-it) |
| VUBI T1 54 S23F | 2 | 16-lead 3x3 QFN | TLV62130RGT - 3-17V 3A Step-Down Converter | [description](http://www.ti.com/product/TLV62130) |
| 51AJ29U 26480CF | 1 | 24-lead 4x4 WQFN | TI LM26480QSQX-CF Dual High-Current Step-Down DC/DC and Dual Linear Regulators | [description](http://www.ti.com/product/LM26480-Q1) |
| 24.000 55 8Y 8B | 1 | 4-lead SMD 3225 | Quartz oscillator, 24 MHz |  |
| C 5A AW | 1 | 8-lead | Atmel ATSHA204 CryptoAuthentication? |  |
| F21A | 1 | 6-pin | TI LM3880MF-1AB Three-Rail Simple Power Sequencer | [datasheet](http://www.ti.com/lit/ds/symlink/lm3880.pdf) |
| C3JEC | 1 | 4-lead 7x1.5 SMD | plastic covered metal case with quartz oscillator; Seiko Epson MC-146 series or its knock-off, exact model unknown | [description](https://www5.epsondevice.com/en/products/crystal_unit/mc146.html) |
| BNA | 1 | 5-pin SOT-23 |  |  |
| CER | 1 | 5-lead 2x1.5 UQFN |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| A9S15, EDB8132B, MX30LF2G/MT29F2G | [[m0100\|Firmware m0100]], [[m0101\|Firmware m0101]] | Takes care of video encoding and controls firmware update process. Controls SD card slot. Consists of loader (01) and application (00).  |

# External interfaces

The board contains one connector:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| U0RX |  |
| U0TX |  |
| 5V |  |
| GND |  |
| A9S_3V3 |  |
| 1.25V |  |
| VBUS |  |
| 3V3 |  |
| DM |  |
| DP |  |
| VDD |  |
| RST |  |
| TDI |  |
| TMS |  |
| TDO |  |
| CLK |  |
| GND |  |
| 1V8 |  |
| GND |  |
| U3_RX |  |
| U3_TX |  |
| ISP |  |
| GND |  |
| O6 |  |
| U2TX |  |
| U2RX |  |
| RSTEX |  |

# Board view

Top of a P01246.01 board:

[![WM321 Camera encoder board v1 A top](P3C-photos/WM321-Camera-encoder-boardv2a-top-mq.jpg)](P3C-photos/WM321-Camera-encoder-boardv2a-top.png)

Bottom of the P01246.01 board:

[![WM321 Camera encoder board v1 A bottom](P3C-photos/WM321-Camera-encoder-boardv2a-btm-mq.jpg)](P3C-photos/WM321-Camera-encoder-boardv2a-btm.png)

Top of a P01246.03 board:

[![WM321 Camera encoder board v3 A top](P3C-photos/WM321-Camera-encoder-boardv3a-top-mq.jpg)](P3C-photos/WM321-Camera-encoder-boardv3a-top.png)

Bottom of the P01246.03 board:

[![WM321 Camera encoder board v3 A bottom](P3C-photos/WM321-Camera-encoder-boardv3a-btm-mq.jpg)](P3C-photos/WM321-Camera-encoder-boardv3a-btm.png)

# Schematics

No schematics available.
