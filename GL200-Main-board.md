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

The GL200 radio transmitter contains all vital elements on one board. The board receives state of control sticks and switches (some of which have their own boards), then transmits the control signal. It also receives the OcuSync video signal and telemetry from the drone and provides USB interface for reading the data and reconfiguring the drone from a mobile device.

# Variants

Only one variant of the RC is known.

| Marking | Overview |
| ------- | ---------------------- |
| GL200A  | First version. |

Variants of the board itself:

| Marking | Overview |
| ------- | ---------------------- |
| P01831.03 |  |
| P01831.06 |  |

# Parts

## Version P01831.06 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Skyworks 77814-1 89193.1 | 1 | 24-pad MCM | SKY77814-11 Power Amplifier Module for LTE and AXGP bands | [description](http://www.skyworksinc.com/Product/1801/SKY77814-11) |
| 78x | 1 |  |  |  |
| ACPD4GD21D3 EDA5167KB | 1 |  |  |  |
| W1A 6o | 17 |  | PMST3904 NPN switching transistor; used for LED driving | [description](https://www.nexperia.com/products/automotive-qualified-products-aec-q100-q101/automotive-bipolar-transistors/general-purpose-bipolar-transistors/switching-transistors-single-double/PMBT3904.html) |
| Leadcore LC1160 S259x8916 403 HA6956 | 1 |  | Power Management Unit and Audio codec, which meets LC1860 requirements |  |
| Leadcore LC1860C 2F21716-323 HM842 08 ARM | 1 |  | Quad-core 1.5GHz ARM Cortex-A7 SoC with Mali-T628 GPU and LTE Cat 4 baseband modem |  |
| 7AA98 JWB30 19TY | 1 | 63-ball 11x9 VFBGA | Micron NAND Flash |  |
| WM9 6b / WM9 71 | 11 |  |  |  |
| PA 6uE | 1 |  |  |  |
| P26.0 D652 | 1 |  |  |  |
| S20 | 1 |  |  |  |
| C3NGC | 1 | 4-lead 7x1.5 SMD | plastic covered metal case with quartz oscillator; Seiko Epson MC-146 series or its knock-off, exact model unknown | [description](https://www5.epsondevice.com/en/products/crystal_unit/mc146.html) |
| STM32 F051K86 GH25Y9U CHN 697 | 1 |  |  |  |
| T120 MBMN | 1 |  | Quartz oscillator, 12MHz |  |
| KL2 | 2 |  |  |  |
| KL3 ON | 2 |  |  |  |
| KJE ON | 2 |  |  |  |
| SBK TI 6CI CJ59 | 1 |  |  |  |
| 2554 TI 6AF S18E | 1 |  |  |  |
| LH7 | 1 | 10-lead UQFN/RSE | High-Speed USB 2.0 1:2 Mux/Demux Switch With Single Enable | [description](http://www.ti.com/product/ts3usb221a) |
| 2015CS AD7V7J | 1 |  |  |  |
| BQ24259 ATEN | 1 |  |  |  |
| 392A M669 O645 | 1 |  |  |  |
| 165 3959 1701 | 1 |  |  |  |
| J1- | 5 |  |  |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| LC1860C |  |  |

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

Top of a P01831.03 board, with green mask layer:

[![GL200a Main board v3 A top](WM220-photos/GL200a-Main-boardv3a-top-mq.jpg)](WM220-photos/GL200a-Main-boardv3a-top.png)

Bottom of the P01831.03 board:

[![GL200a Main board v3 A btm](WM220-photos/GL200a-Main-boardv3a-btm-mq.jpg)](WM220-photos/GL200a-Main-boardv3a-btm.png)

Top of a P01831.06 board:

[![GL200a Main board v6 A top](WM220-photos/GL200a-Main-boardv6a-top-mq.jpg)](WM220-photos/GL200a-Main-boardv6a-top.png)

Bottom of the P01831.06 board:

[![GL200a Main board v6 A btm](WM220-photos/GL200a-Main-boardv6a-btm-mq.jpg)](WM220-photos/GL200a-Main-boardv6a-btm.png)

Top of another P01831.06 board, with Test Point names layer:

[![GL200a Main board v6 B top](WM220-photos/GL200a-Main-boardv6b-top-mq.jpg)](WM220-photos/GL200a-Main-boardv6b-top.png)

Bottom of the P01831.06 board:

[![GL200a Main board v6 B btm](WM220-photos/GL200a-Main-boardv6b-btm-mq.jpg)](WM220-photos/GL200a-Main-boardv6b-btm.png)

# Schematics

No schematics available.
