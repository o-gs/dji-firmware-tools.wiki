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

The GL300 radio transmitter contains all vital elements on one board. The board is responsible of reading state of control sticks and switches, doing proper ADC conversion, then transmitting the control signal. But it also receives the Lightbridge video signal and telemetry from the drone, transcodes it and provides USB interface for reading the data and reconfiguring the drone from a mobile device.

# Variants

There are 3 variants of GL300 controller used in P3X/P3S products, and additional variants for P4. Very similar boards are also used in [[GL658 remote controllers|GL658 Main board]].

| Marking | Overview |
| ------- | ---------------------- |
| GL300A  | Used in first revisions of P3X and P3S. Requires video transcoder on the USB board. |
| GL300B  | Update for later P3X and P3S drones; video transcoding was moved to a chip within the board, and newer USB controller was used. |
| GL300C  | Came out with P4, but also used for new P3X and P3S drones since. |
| GL300E  | Used in P4P. |

Variants of the board itself:

| Marking | Overview |
| ------- | ---------------------- |
| WM610_GRCP_MAIN_V3 | Mostly used in [[GL658 Inspire controller\|GL658 Main board]]; some evidence suggests that board was also used in early GL300A, but only this Altera V version. |
| P01024.07 | The usual GL300A board. |
| P01298.01 | Board used in GL300B, USB controller has changed and power estimation hardware was added.  |
| P01298.05 | Board introduced in GL300C, but also found in newer GL300B. A switch in Lightbridge implementation was made from FPGA to ASIC chip, and NXP micro-controller was switched to lower model. Since 3 BGA chips were replaced by LQFP packages, this version should be much easier to repair at home. |
| P01298.08 | Late GL300C board. |

# Parts

## Version P01024.0? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Altera Cyclone V 5CEFA4U19I7 | 1 | 484-ball UFBGA | FPGA; Cyclone V E model 5CEA4, Ultra Fineline 484 pin [BGA package](https://en.wikipedia.org/wiki/Ball_grid_array), temp. range -40 to 100 deg C | [description](https://www.altera.com/products/fpga/cyclone-series/cyclone-v/overview.html) |
| NXP LPC1765 | 1 |  | Either LPC1765 or LPC1768; Cortex-M3 microcontroller | [description](https://www.nxp.com/products/processors-and-microcontrollers/arm-based-processors-and-mcus/lpc-cortex-m-mcus/lpc1700-cortex-m3/256kb-flash-64kb-sram-usb-tfbga100-package:LPC1765FET100) |
| CY7C68013 | 1 |  | High-Speed USB Peripheral Controller |  |
| C9257 TI144W 2265 | 1 |  | markings read error? |  |
| NS S58810 17YC1 4H1 | 1 |  | National Semiconductor logo; markings read error? |  |
| HYDZ | 1 |  | Piezoelectronic Buzzer |  |

## Version P01298.01 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Altera Cyclone V 5CEFA4U19I7 | 1 | 484-ball UFBGA | FPGA; Cyclone V E model 5CEA4, Ultra Fineline 484 pin [BGA package](https://en.wikipedia.org/wiki/Ball_grid_array), temp. range -40 to 100 deg C | [description](https://www.altera.com/products/fpga/cyclone-series/cyclone-v/overview.html) |
| 25Q128A | 1 | 8-pin 4x5 SOP | Serial flash storing FPGA bitstream |  |
| NXP LPC1765FET100 8AK902.1 09 ZSD1513A | 1 |  | Cortex-M3 microcontroller | [description]( https://www.nxp.com/products/processors-and-microcontrollers/arm-based-processors-and-mcus/lpc-cortex-m-mcus/lpc1700-cortex-m3/256kb-flash-64kb-sram-usb-tfbga100-package:LPC1765FET100) |
| CYUSB2014-BZX C 1525 A 33 PHI CYP 620145 | 1 |  | SuperSpeed USB Controller | [description](http://www.cypress.com/part/cyusb2014-bzxc) |
| Analog Devices AD9363 B8CZ | 1 |  | RF Agile Transceiver | [description](http://www.analog.com/en/products/rf-microwave/integrated-transceivers-transmitters-receivers/wideband-transceivers-ic/ad9363.html) |
| S86C M55 | 1 |  |  |  |
| AEUF | 4 |  | Buck converter |  |
| PA 5QA | 1 | 3x3 UDFN/WSON | Mini Linear Regultor; part used is DI&nbsp;AP7361ADJ, but it could also be TI&nbsp;TPS7A16 | [DI&nbsp;datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) [TI&nbsp;description](http://www.ti.com/product/TPS7A16) |
| C 5A AS | 1 | 8-lead | Atmel ATSHA204 CryptoAuthentication |  |
| HYDZ | 1 |  | Piezoelectronic Buzzer |  |

## Version P01298.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Artosyn AR8003 CAF202 1542 | 1 |  | RF transceiver |  |
| Artosyn AR8001 549P501N | 1 |  | Video encoder |  |
| NXP LPC1549JBD100 SCA352.1 30 ZSD15452A | 1 |  | Motion Control 32-bit Microcontroller based on ARM Cortex-M3 | [description](http://www.nxp.com/products/microcontrollers-and-processors/arm-processors/lpc-cortex-m-mcus/lpc1500-cortex-m3/motion-control-32-bit-microcontroller-based-on-arm-cortex-m3:LPC1549) |
| CYUSB2014-BZX C 1543 A 33 PHI CYP 635498 squareC | 1 |  | SuperSpeed USB Controller | [description](http://www.cypress.com/part/cyusb2014-bzxc) |
| CW2015CWAD | 1 |  | power estimating | [description](https://web.archive.org/web/20190201003814/http://www.cellwise-semi.com/en/ProductView.asp?ID=154) [datasheet](https://datasheetspdf.com/pdf-file/1347387/Cellwise/CW2015/1) |
| S86C M57 | 1 |  |  |  |
| AEUF | 1 |  |  |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| ? | [[m0605\|Firmware m0605]] | Unknown; included in C1 FW packages |
| NXP LPC1765 | [[m1400\|Firmware m1400]] | Radio controller i/o processor in GL300a/b |
| NXP LPC1549 | [[m1401\|Firmware m1401]] | Radio controller i/o processor in GL300c |
| Cypress CYUSB2014 | [[m1601\|Firmware m1601]] | Lightbridge technology data serializer |
| Cypress CY7C68013 | [[m1600\|Firmware m1600]] | Lightbridge technology data serializer |
| FPGA | [[m2003\|Firmware m2003]] | Lightbridge 2 communication FPGA hardware model |
| FPGA | [[m2002\|Firmware m2002]] | Lightbridge communication FPGA hardware model |
| FPGA | [[m2001\|Firmware m2001]] | Lightbridge communication FPGA hardware model |
| FPGA | [[m2000\|Firmware m2000]] | Lightbridge communication FPGA hardware model |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

## Button combinations

Some of RC button combinations have special functions. Note that Cam Settings Dial wheel can not only be rotated, but also pressed. Location of each button can be found in the official manual.

| Combination           | Overview |
| --------------------- | ---------------------- |
| when RC is off, hold: C1, C2, Vid Record, Cam Settings Dial buttons simultaneously, while turning it on | Failsafe boot mode, for emergency firmware update. It worked if the status LED turned blue. |
| when RC is off, hold: C1, Shutter buttons simultaneously, while turning it on | Unknown mode. It worked if the status LED turned blue. |
| when RC is on, hold: C1, C2, Shutter buttons simultaneously, while turning it off | Restore factory settings. It worked if a special quick audio queue was played. |
| when RC is on, hold: C1, C2, Vid Record buttons simultaneously, until beep (dash-dot-dot) | Special mode selection; lasts only ~3 seconds. From there you can enter RC Linking Mode by pressing Cam Settings Dial button. Cancel by pressing playback button. |

## Test pads

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| PMODE0 | Boot mode selector bit 0 for Cypress chip |
| PMODE1 | Boot mode selector bit 1 for Cypress chip |
| PMODE2 | Boot mode selector bit 2 for Cypress chip |
| 1765_RX | receive for Cypress chip |
| 1765_TX | transmit for Cypress chip |
| TODO |  |

# Board view

Top of a WM610_GRCP_MAIN_V3 board from early P3X:

[![GL300a Main board v3 top](P3X-photos/GL300a-Main-boardv1b-top-mq.jpg)](P3X-photos/GL300a-Main-boardv1b-top.png)

Bottom of the WM610_GRCP_MAIN_V3 board:

[![GL300a Main board v3 btm](P3X-photos/GL300a-Main-boardv1b-btm-mq.jpg)](P3X-photos/GL300a-Main-boardv1b-btm.png)

Top of a P01024.07 board:

[![GL300a Main board v7 top](P3X-photos/GL300a-Main-boardv7a-top-mq.jpg)](P3X-photos/GL300a-Main-boardv7a-top.png)

Bottom of the P01024.07 board:

[![GL300a Main board v7 bottom](P3X-photos/GL300a-Main-boardv7a-btm-mq.jpg)](P3X-photos/GL300a-Main-boardv7a-btm.png)

Top of a P01298.01 board:

[![GL300b Main board v3 top](P3X-photos/GL300b-Main-boardv1c-top-mq.jpg)](P3X-photos/GL300b-Main-boardv1c-top.png)

Bottom of the P01298.01 board:

[![GL300b Main board v3 bottom](P3X-photos/GL300b-Main-boardv1c-btm-mq.jpg)](P3X-photos/GL300b-Main-boardv1c-btm.png)

Top of another P01298.01 board:

[![GL300b Main board v1 top](P3X-photos/GL300b-Main-boardv1a-top-mq.jpg)](P3X-photos/GL300b-Main-boardv1a-top.png)

Bottom of an unknown GL300A board:

[![GL300a Main board vX B btm](P3X-photos/GL300a-Main-boardvXb-btm-mq.jpg)](P3X-photos/GL300a-Main-boardvXb-btm.png)

Bottom of another unknown GL300A board:

[![GL300a Main board vX C btm](P3X-photos/GL300a-Main-boardvXc-btm-mq.jpg)](P3X-photos/GL300a-Main-boardvXc-btm.png)

Top of an unknown P01298.0? (<05) board from P3X:

[![GL300b Main board v1 b top](P3X-photos/GL300b-Main-boardv1b-top-mq.jpg)](P3X-photos/GL300b-Main-boardv1b-top.png)

Bottom of the unknown P01298.0? board:

[![GL300b Main board v1 b btm](P3X-photos/GL300b-Main-boardv1b-btm-mq.jpg)](P3X-photos/GL300b-Main-boardv1b-btm.png)

Top of a P01298.05 board from P4:

[![GL300c Main board v5 a top](P3X-photos/GL300c-Main-boardv5a-top-mq.jpg)](P3X-photos/GL300c-Main-boardv5a-top.png)

Bottom of the P01298.05 board:

[![GL300c Main board v5 a bottom](P3X-photos/GL300c-Main-boardv5a-btm-mq.jpg)](P3X-photos/GL300c-Main-boardv5a-btm.png)

Top of another P01298.05 board from P4:

[![GL300c Main board v5 b top](P3X-photos/GL300c-Main-boardv5b-top-mq.jpg)](P3X-photos/GL300c-Main-boardv5b-top.png)

Bottom of an unknown GL300C board:

[![GL300c Main board vX btm](P3X-photos/GL300c-Main-boardvXa-btm-mq.jpg)](P3X-photos/GL300c-Main-boardvXa-btm.png)

Top of yet another P01298.05 board, with FFC connector damage:

[![GL300c Main board v5 C top](P3X-photos/GL300c-Main-boardv5c-top-mq.jpg)](P3X-photos/GL300c-Main-boardv5c-top.png)

Bottom of the P01298.05 board:

[![GL300c Main board v5 C btm](P3X-photos/GL300c-Main-boardv5c-btm-mq.jpg)](P3X-photos/GL300c-Main-boardv5c-btm.png)

Top of P01298.08 board:

[![GL300c Main board v8 A top](P3X-photos/GL300c-Main-boardv8a-top-mq.jpg)](P3X-photos/GL300c-Main-boardv8a-top.png)  
*<sup>Photo donated by Jef Drones</sup>*

Bottom of the P01298.08 board:

[![GL300c Main board v8 A btm](P3X-photos/GL300c-Main-boardv8a-btm-mq.jpg)](P3X-photos/GL300c-Main-boardv8a-btm.png)  
*<sup>Photo donated by Jef Drones</sup>*

# Schematics

No schematics available.
