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

The Air Side OFDM Transceiver board is responsible for pairing with Ground Side and communicating with it. The name comes from [Orthogonal Frequency Division Multiplexing](https://en.wikipedia.org/wiki/Orthogonal_frequency-division_multiplexing) - which is a way of transferring broadband data. It implements the Lightbridge technology, and is transferring both data packets and video stream.

# Variants

Known versions of the board are listed below. Additinally, the board is very similar to [[IG810 Air OFDM Transceiver board]].

| Marking               | Overview |
| --------------------- | ---------------------- |
| IG800_ABP.V1 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| AD9363 | 1 | 144-ball 10x10 CSP-BGA | Analog Devices Agile Radio frequency (RF) 2x2 transceiver with integrated 12-bit DACs and ADCs; Lightbridge RF transceiver | [description](http://www.analog.com/en/products/rf-microwave/integrated-transceivers-transmitters-receivers/wideband-transceivers-ic/ad9363.html) |
| Altera Cyclone | 1 | UFBGA | FPGA; Lightbridge digital data scrambler; handles input and output data streams of the RF transceiver | [description](https://www.altera.com/products/fpga/cyclone-series/cyclone-v/overview.html) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| Altera Cyclone + Flash | [[m1900\|Firmware m1900]] | Lightbridge FPGA air part; NAND flash memory stores the programming and the FPGA chip reads it during each startup. |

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

Top of a IG800_ABP.V1 board:

[![IG800 Air OFDM Transceiver board v1 A top](LB-photos/IG800-Air-OFDM-Transceiver-boardv1a-top-mq.jpg)](LB-photos/IG800-Air-OFDM-Transceiver-boardv1a-top.png)

Bottom of the IG800_ABP.V1 board:

[![IG800 Air OFDM Transceiver board v1 A bottom](LB-photos/IG800-Air-OFDM-Transceiver-boardv1a-btm-mq.jpg)](LB-photos/IG800-Air-OFDM-Transceiver-boardv1a-btm.png)

# Schematics

No schematics available.
