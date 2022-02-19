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

The board acts as battery power relay and contains all four Electronic Speed Control circuits of the quadcopter.

# Variants

Only one version of the module is known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP001363.02 | The first version. |
| PP001363.03 |  |

Size of the board, measured at envelope (outermost points), is 32.0 x 33.9 mm.

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| 7934 GV842Y | 12 | DFN3x3A-8L_EP | AON7934, 30V Dual Asymmetric N-Channel MOSFET |  |
| Dji IESC3000 DH1244 | 1 |  | TMS320F280 |  |
| 6407 BA950 | 1 |  | AON6407 |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| IESC3000 (TMS320F280) | [[m1200\|Firmware m1200]]-[[m1203\|Firmware m1200]] | Electronic speed control programming. |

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

Top of a PP001363.02 board:

[![WM160 ESC and Power board v2 A top](WM160-photos/WM160-ESC-Power-boardv2a-top-mq.jpg)](WM160-photos/WM160-ESC-Power-boardv2a-top.png)

Bottom of the PP001363.02 board:

[![WM160 ESC and Power board v2 A btm](WM160-photos/WM160-ESC-Power-boardv2a-btm-mq.jpg)](WM160-photos/WM160-ESC-Power-boardv2a-btm.png)

Top of a clean PCB from PP001363.0x board:

[![WM160 ESC and Power board v2 B top](WM160-photos/WM160-ESC-Power-boardv2b-top-mq.jpg)](WM160-photos/WM160-ESC-Power-boardv2b-top.png)

Bottom of the clean PCB from PP001363.0x board:

[![WM160 ESC and Power board v2 B btm](WM160-photos/WM160-ESC-Power-boardv2b-btm-mq.jpg)](WM160-photos/WM160-ESC-Power-boardv2b-btm.png)

Top of a PP0013xx.0x board:

[![WM160 ESC and Power board v1 A top](WM160-photos/WM160-ESC-Power-boardv1a-top-mq.jpg)](WM160-photos/WM160-ESC-Power-boardv1a-top.png)

# Schematics

The following schematics were made by enthusiasts:
* [Mavic Mini ESC Power Board diagnosis, voltages - description A - image](https://raw.githubusercontent.com/o-gs/dji-hardware-schematics/master/mavic_mini_esc_power_board/mavic_mini_esc_power_board_fix_diagnosis.png)
* [Mavic Mini ESC Power Board diagnosis, voltages - description B - PDF](https://github.com/o-gs/dji-hardware-schematics/blob/master/mavic_mini_esc_power_board/mavic_mini_esc_power_board_fix_diagnosis-2.pdf)
