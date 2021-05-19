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
| P03067.03 | The first version. |
| P03067.04 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| H3 | 1 | FBGA | "Eagle", Custom ASIC based [Imagination Technologies](https://en.wikipedia.org/wiki/Imagination_Technologies) IP, Cortex-A7 CPU, PowerVR e5500 encoder, TrustZone |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| H3 Eagle | [[m0801\|Firmware m0801]] |  |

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

# Schematics

No schematics available.
