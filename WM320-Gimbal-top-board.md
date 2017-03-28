# Function

The top gimbal board is responsible for video processing and encoding for both SD-card output and live FPV feed. It also controls the gimbal.

# Variants

There are multiple versions of the board. For each version, there are two sub-variants which differ in the amount of components mounted on the board - P3S version in which Ambarella chip controls both video channels, and P3X version which contains additional hardware compressor for FPV feed. When Ambarella chip is focused only on SD-card video output, it is able to process 4K video.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01069.07 |  |

# Parts

## P01069.07 components

| Marking               | Function | Specification |
| --------------------- | ---------------------- | --------------- |
| DM365ZCE30 4AAV0IW 570 GI | TMS320DM365 Digital Media System-on-Chip | [datasheet](www.ti.com/lit/pdf/SPRS457) |
| Elpida B8132B3PB-1D-F 14360R92100 | Embedded LPDDR2 SDRAM |  |
| Ambarella A9-A1-RH A1501 X1501-AN1 1R1 A9S75 | Ultra HD 4K Camera SoC | [datasheet](https://www.ambarella.com/uploads/docs/A9-product-brief.pdf) |
| ARM1 STM32 F407IGH6 HPADU VQ KOR HP 501 |  |  |
| ISSI 1511 IS43DP16649B-250BLI K083 8KN373000V1 CHN |  |  |
| DSPIC33 ?128 ?C504 1502J70  |  |  |
| DAJ T1 51X DEX3 | Marking read mistake? |  |
| YUBI T1 48 SOOF | Marking read mistake? |  |

# Programming

TODO

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of the 4K v7 board:

[![WM320 Gimbal top board v7 top](P3X-photos/WM320-Gimbal-top-boardv7-top-mq.jpg)](P3X-photos/WM320-Gimbal-top-boardv7-top.png)

Bottom of the 4K v7 board:

[![WM320 Gimbal top board v7 bottom](P3X-photos/WM320-Gimbal-top-boardv7-btm-mq.jpg)](P3X-photos/WM320-Gimbal-top-boardv7-btm.png)

Top of another 4K v7 board, with more component markings visible:

[![WM320 Gimbal another top board v7 top](P3X-photos/WM320-Gimbal-top-boardv7b-top-mq.jpg)](P3X-photos/WM320-Gimbal-top-boardv7b-top.png)

# Schematics

No schematics available.
