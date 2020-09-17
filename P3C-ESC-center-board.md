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

The ESC center board contains all four Electronic Speed Control circuits of the quadcopter. Flight controller (also called Main Controller) is placed on a separate board, soldered at the top of the ESC center board. In P3C, the radio receiver board is soldered on the ESC center board too. This board also acts as a relay for connectors which link all other modules to the Flight Controller.

# Variants

There are multiple versions of the board.

| Marking            | Overview |
| ------------------ | ---------------------- |
| P01103.05          | Ph3 Standard board |
| P01103.06          | Ph3 Standard board update |
| P03077.01          | Ph3 SE board |

# Parts

## Version P01103.06 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| PA 5TD | 1 | 3x3 UDFN/WSON | Mini Linear Regultor; part used is DI&nbsp;AP7361ADJ, but it could also be TI&nbsp;TPS7A16 | [DI&nbsp;datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) [TI&nbsp;description](http://www.ti.com/product/TPS7A16) |
| AC | 1 | SOD323 | ZMV831A Silicon 28V hyperabrupt varactor diode | [description](http://www.elenota.pl/datasheet-pdf/57391/Zetex/ZMV831A) |
| W1A 54 | 4 |  | PMST3904 NPN switching transistor; used for LED driving | [description](https://www.nexperia.com/products/automotive-qualified-products-aec-q100-q101/automotive-bipolar-transistors/general-purpose-bipolar-transistors/switching-transistors-single-double/PMBT3904.html) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| TODO |  |  |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO  |  |

# Board view

Top of a P01103.05 board:

[![P3C ESC center board v5 A with MC top](P3C-photos/P3C-ESC-center-boardv5a-with-MC-top-mq.jpg)](P3C-photos/P3C-ESC-center-boardv5a-with-MC-top.png)

Bottom of the P01103.05 board:

[![P3C ESC center board v5 A with MC bottom](P3C-photos/P3C-ESC-center-boardv5a-with-MC-btm-mq.jpg)](P3C-photos/P3C-ESC-center-boardv5a-with-MC-btm.png)

Top of a P01103.06 board:

[![P3C ESC center board v6 A with MC top](P3C-photos/P3C-ESC-center-boardv6a-with-MC-top-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6a-with-MC-top.png)

Bottom of the P01103.06 board:

[![P3C ESC center board v6 A with MC bottom](P3C-photos/P3C-ESC-center-boardv6a-with-MC-btm-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6a-with-MC-btm.png)

Side view on top of a second P01103.06 board:

[![P3C ESC center board v6 B with MC top perspective 1](P3C-photos/P3C-ESC-center-boardv6b-with-MC-top-pers1-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6b-with-MC-top-pers1.png)

[![P3C ESC center board v6 B with MC top perspective 2](P3C-photos/P3C-ESC-center-boardv6b-with-MC-top-pers2-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6b-with-MC-top-pers2.png)

Bottom of the P01103.06 board:

[![P3C ESC center board v6 B with MC bottom](P3C-photos/P3C-ESC-center-boardv6b-with-MC-btm-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6b-with-MC-btm.png)

Top of a third P01103.06 board:

[![P3C ESC center board v6 C with MC top](P3C-photos/P3C-ESC-center-boardv6c-with-MC-top-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6c-with-MC-top.png)

Bottom of the P01103.06 board:

[![P3C ESC center board v6 C with MC bottom](P3C-photos/P3C-ESC-center-boardv6c-with-MC-btm-mq.jpg)](P3C-photos/P3C-ESC-center-boardv6c-with-MC-btm.png)

# Schematics

No schematics available.
