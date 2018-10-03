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

The board stores most of computational power of the drone. It contains video encoder for both FPV and SD-card, but also video recognition for positioning (VPS) and gesture control. It also contains [transciever](https://en.wikipedia.org/wiki/Transceiver) and high-frequency components which make up Ocusync radio channel.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01549.07 | The first version. |
| P01817.08 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| ACP ACPD4GD31D3 | 1 |  |  |  |
| Skyworks 77814-1 87144.1 1605 MX | 1 | 24-pad MCM | SKY77814-11 Power Amplifier Module for LTE and AXGP bands | [description](http://www.skyworksinc.com/Product/1801/SKY77814-11) |
| S 20 | 3 | 6-lead 1.5x1.5 QFN-33 | SKY13320-374LF: 0.1-6.0 GHz GaAs SPDT Switch | [description](http://www.skyworksinc.com/Product/613/SKY13320-374LF) [datasheet](http://www.skyworksinc.com/uploads/documents/SKY77814_11_203215A.pdf) |
| 78B | 2 |  |  |  |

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

Top of a P01549.07 board:

[![WM220 Encoder VPS and Tcx board v7 A top](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv7a-top-mq.jpg)](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv7a-top.png)

Bottom of the P01549.07 board:

[![WM220 Encoder VPS and Tcx board v7 A bottom](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv7a-btm-mq.jpg)](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv7a-btm.png)

Top of a P01817.08 board:

[![WM220 Encoder VPS and Tcx board v8 A top](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8a-top-mq.jpg)](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8a-top.png)

Bottom of the P01817.08 board:

[![WM220 Encoder VPS and Tcx board v8 A bottom](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8a-btm-mq.jpg)](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8a-btm.png)

Top of another P01817.08 board:

[![WM220 Encoder VPS and Tcx board v8 B top](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8b-top-mq.jpg)](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8b-top.png)

Bottom of the P01817.08 board:

[![WM220 Encoder VPS and Tcx board v8 B bottom](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8b-btm-mq.jpg)](WM220-photos/WM220-Encoder-VPS-and-Tcx-boardv8b-btm.png)

# Schematics

No schematics available.
