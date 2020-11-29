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

The Gimbal Driver Pitch board contains ICs to drive the Pitch Motor.

# Variants

Only 2 variants were created for Phantom 2 gimbals; newer ones were designated for Phantom 3.

| Marking               | Overview |
| --------------------- | ---------------------- |
| Driver Pitch V2       |  |

# Parts

## Version Driver Pitch V? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| HV232Q 4CM ACVS G4  | 1 |  | 3.3V CAN transciever | [datasheet](http://www.ti.com/lit/gpn/sn65hvd231q) |
| AEKF | 1 | 8-pin SOT23 | Maxim MAX3051EKA-T CAN Transceiver | [datasheet](https://datasheets.maximintegrated.com/en/ds/MAX3051.pdf) |
| MPFA 3806 | 1 |  |  |  |
| ADEF 329  | 3 |  | MP1907GQ QFN10; 100V, 2.5A, High Frequency Half-bridge Gate Driver | [description](https://www.monolithicpower.com/Products/Product-Detail/439/DC-DCPowerConversion/MOSFETDrivers/MP1907) |
| 7804 | 3 |  | AON7804 30V Dual N-Channel MOSFET | [datasheet](http://www.aosmd.com/pdfs/datasheet/aon7804.pdf) |
| DSPIC33 EP128 MC504 ? | 1 |  | digital signal controller; 70 MIPS core with integrated DSP and enhanced on-chip peripherals; motor control MCU | [description](http://www.microchip.com/wwwproducts/en/dsPIC33EP128MC504) |
| pot-3 | 1 |  | RDC506002A potentiometer; resistance 6 - 10 kOhm; used for sensing arm position | [description](http://www.alps.com/prod/info/E/HTML/Sensor/Position/RDC50/RDC50_list.html) |
| T120 | 1 |  | Quartz oscillator, 12 MHz |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DSPIC33 | [[gimbal arm Firmware\|Firmware DSPIC33 gimbal arm]] | Gimbal pitch control; reads pitch arm position [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) and supplies control signal to the motor driver circuit. Pre-programmed and not included in firmware updates. |

# External interfaces

There are two connectors on the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 14-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector |
| 10-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector |

# Service interfaces

The service pads marking and placement is identical to the [[WM320 Gimbal driver roll board|WM320 Gimbal driver roll]].

# Board view

Top of a Driver Pitch V2 board:

[![CV310 Gimbal driver pitch v2 top](P330-photos/CV310-Gimbal-driver-pitch-boardv2a-top-mq.jpg)](P330-photos/CV310-Gimbal-driver-pitch-boardv2a-top.png)

Bottom of the Driver Pitch V2 board:

[![CV310 Gimbal driver pitch v2 bottom](P330-photos/CV310-Gimbal-driver-pitch-boardv2a-btm-mq.jpg)](P330-photos/CV310-Gimbal-driver-pitch-boardv2a-btm.png)

# Schematics

No schematics available.
