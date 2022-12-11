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

The Gimbal Driver Roll board contains ICs to drive the Roll Motor.

# Variants

Boards for P3X start from V3, as older versions were for P2V. Each roll board variant has a corresponding [[pitch board|WM320 Gimbal driver pitch]] variant.

| Marking               | Overview |
| --------------------- | ---------------------- |
| Driver Roll V2        | Phantom 2 Vision+ |
| Driver Roll V3        | Phantom 3 Pro/Adv early |
| P00953.04             | Phantom 3 Pro/Adv update 1 |
| P00953.05             | Phantom 3 Pro/Adv update 2 |

# Parts

## Version Driver Roll V? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| HV232Q 4CM ACVS G4  | 1 |  | 3.3V CAN transciever | [datasheet](http://www.ti.com/lit/gpn/sn65hvd231q) |
| RC43 | 1 |  |  |  |
| MPFA 3606 967 M | 1 |  |  |  |
| T120 MeMo | 1 |  | Quartz oscillator, 12 MHz |  |
| ADEF 044/ ADEE 817  | 3 |  | MP1907GQ QFN10; 100V, 2.5A, High Frequency Half-bridge Gate Driver | [description](https://www.monolithicpower.com/Products/Product-Detail/439/DC-DCPowerConversion/MOSFETDrivers/MP1907) |
| 7804 GV5K18 | 3 |  | AON7804 30V Dual N-Channel MOSFET; motor control transistors | [datasheet](http://www.aosmd.com/pdfs/datasheet/aon7804.pdf) |
| DSPIC33 EP32 MC504 15095 | 1 |  | digital signal controller; 70 MIPS core with integrated DSP and enhanced on-chip peripherals; 44/VTLA package; motor control MCU | [description](http://www.microchip.com/wwwproducts/en/dsPIC33EP32MC504) |
| pot-3 | 1 |  | RDC506002A potentiometer; resistance 6 - 10 kOhm; used for sensing arm position | [description](https://web.archive.org/web/20160922083849/http://www.alps.com/prod/info/E/HTML/Sensor/Position/RDC50/RDC50_list.html) [datasheet](https://tech.alpsalpine.com/assets/products/catalog/rdc50.en.pdf) |

## Version P00953.0? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| HV232Q 57D ABD5 G4 | 1 |  | 3.3V CAN transciever | [datasheet](http://www.ti.com/lit/gpn/sn65hvd231q) |
| DRV8313 571C AQKP | 1 |  | 2.5A Three Phase Brushless DC Motor Driver (PWM Ctrl) | [description](http://www.ti.com/product/DRV8313) |
| T120 | 1 |  | Quartz oscillator, 12 MHz |  |
| pot-3 | 1 |  | RDC506002A potentiometer; resistance 6 - 10 kOhm; used for sensing arm position | [description](https://web.archive.org/web/20160922083849/http://www.alps.com/prod/info/E/HTML/Sensor/Position/RDC50/RDC50_list.html) [datasheet](https://tech.alpsalpine.com/assets/products/catalog/rdc50.en.pdf) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DSPIC33 | [[gimbal arm Firmware\|Firmware DSPIC33 gimbal arm]] | Gimbal roll control; reads roll arm position [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) and supplies control signal to the motor driver circuit. Pre-programmed and not included in firmware updates. |

# External interfaces

There are two connectors on the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 14-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector |
| 10-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector; supplies 12V power and CAN bus connection |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| PGND |  |
| A |  |
| B |  |
| C |  |
| 12V |  |
| 5V |  |
| 3V3 |  |
| CAN_H |  |
| CAN_L |  |
| PGEC |  |
| PGED |  |
| CLT |  |
| HSA1 |  |
| HSA2 |  |
| HSA3 |  |
| GND |  |

# Board view

Top of a Driver Roll V3 board:

[![WM320 Gimbal driver roll v3 top](P3X-photos/WM320-Gimbal-driver-roll-boardv3a-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv3a-top.png)

Bottom of the Driver Roll V3 board:

[![WM320 Gimbal driver roll v3 bottom](P3X-photos/WM320-Gimbal-driver-roll-boardv3a-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv3a-btm.png)

Top of a second Driver Roll V3 board:

[![WM320 Gimbal driver roll v3 B top](P3X-photos/WM320-Gimbal-driver-roll-boardv3b-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv3b-top.png)

Bottom of the Driver Roll V3 board:

[![WM320 Gimbal driver roll v3 B bottom](P3X-photos/WM320-Gimbal-driver-roll-boardv3b-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv3b-btm.png)

Top of a third Driver Roll V3 board:

[![WM320 Gimbal driver roll v3 C top](P3X-photos/WM320-Gimbal-driver-roll-boardv3c-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv3c-top.png)

Bottom of the third Driver Roll V3 board:

[![WM320 Gimbal driver roll v3 C bottom](P3X-photos/WM320-Gimbal-driver-roll-boardv3c-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv3c-btm.png)

Top of a P00953.04 board:

[![WM320 Gimbal driver roll v4 A top](P3X-photos/WM320-Gimbal-driver-roll-boardv4a-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv4a-top.png)

Bottom of the P00953.04 board:

[![WM320 Gimbal driver roll v4 A bottom](P3X-photos/WM320-Gimbal-driver-roll-boardv4a-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv4a-btm.png)

Top of a second P00953.04 board:

[![WM320 Gimbal driver roll v4 B top](P3X-photos/WM320-Gimbal-driver-roll-boardv4b-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv4b-top.png)

Bottom of the P00953.04 board:

[![WM320 Gimbal driver roll v4 B bottom](P3X-photos/WM320-Gimbal-driver-roll-boardv4b-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-boardv4b-btm.png)

View on the P00953.04 clean PCB (without components):

[![WM320 Gimbal driver roll pcb v4 top](P3X-photos/WM320-Gimbal-driver-roll-pcbv4-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-pcbv4-top.png)

[![WM320 Gimbal driver roll pcb v4 bottom](P3X-photos/WM320-Gimbal-driver-roll-pcbv4-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-roll-pcbv4-btm.png)

Top of the P00953.05 board:

![WM320 Gimbal driver roll v5 top](P3X-photos/WM320-Gimbal-driver-roll-boardv5-top.png)

# Schematics

## Functional diagram

```mermaid
flowchart LR
    Gimbal-FFC-cable((FFC))-- CAN<br/>bus ---GDR-CAN-tx/rx[CAN<br/>tx/rx]
    subgraph Gimbal driver roll
    GDR-CAN-tx/rx[CAN<br/>tx/rx]---GDR-uC[uC<br/>DSPIC33]
    GDR-Xlat(quartz<br/>oscillator)---GDR-uC
    subgraph BLDC IC / MOSFETs
    GDR-motor-mosfet-pair-a(2x<br/>n-MOS)
    GDR-motor-mosfet-pair-b(2x<br/>n-MOS)
    GDR-motor-mosfet-pair-c(2x<br/>n-MOS)
    GDR-half-bridge-driver-a[half-bridge<br/>driver]
    GDR-half-bridge-driver-b[half-bridge<br/>driver]
    GDR-half-bridge-driver-c[half-bridge<br/>driver]
    GDR-half-bridge-driver-a---GDR-motor-mosfet-pair-a
    GDR-half-bridge-driver-b---GDR-motor-mosfet-pair-b
    GDR-half-bridge-driver-c---GDR-motor-mosfet-pair-c
    end
    GDR-uC---GDR-half-bridge-driver-a
    GDR-uC---GDR-half-bridge-driver-b
    GDR-uC---GDR-half-bridge-driver-c
    GDR-uC---GDR-potentiometer
    GDR-potentiometer(potentiometer)
    end
    GDR-brushless-motor((roll<br/>brushless<br/>motor))
    GDR-potentiometer-. shaft<br/>position .-GDR-brushless-motor
    GDR-motor-mosfet-pair-a---GDR-brushless-motor
    GDR-motor-mosfet-pair-b---GDR-brushless-motor
    GDR-motor-mosfet-pair-c---GDR-brushless-motor
```

The driver receives commands in form of CAN packets, and sends back momentary position and status.
The packets are composed by the small micro-controller, which drives gates on pairs of MOS
transistors providing proper phases for the motor. The MOS transistors can be either discrete
parts with separate half-bridge drivers, or closed within one dedicated chip - depending on
version of the board. The micro-controller also receives feedback by reading a potentiometer
which is attached to shaft of the motor.

## Hardware schematics

The following schematics were made by enthusiasts:
* [Phantom 3 Pro Overview (simplified schematic) - KiCad/PDF](https://github.com/o-gs/dji-hardware-schematics/blob/master/phantom_3_pro_overview/phantom_3_pro_overview.pdf)
