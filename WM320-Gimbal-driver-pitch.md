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

Boards for P3X start from V3. Each pitch board variant has a corresponding [[roll board|WM320 Gimbal driver roll]] variant.

| Marking               | Overview |
| --------------------- | ---------------------- |
| Driver Pitch V3       | Phantom 3 Pro/Adv early |
| Driver Pitch V4       | Phantom 3 Pro/Adv update 1 |
| P00954.05             | Phantom 3 Pro/Adv update 2 |

# Parts

## Version Driver Pitch V? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| HV232Q 4CM ACVS G4  | 1 |  | 3.3V CAN transciever | [datasheet](http://www.ti.com/lit/gpn/sn65hvd231q) |
| MPFA 3806 967 M | 1 |  |  |  |
| ADEF 329  | 3 |  | MP1907GQ QFN10; 100V, 2.5A, High Frequency Half-bridge Gate Driver | [description](https://www.monolithicpower.com/Products/Product-Detail/439/DC-DCPowerConversion/MOSFETDrivers/MP1907) |
| 7804 | 3 |  | AON7804 30V Dual N-Channel MOSFET | [datasheet](http://www.aosmd.com/pdfs/datasheet/aon7804.pdf) |
| DSPIC33 EP128 MC504 ? | 1 |  | digital signal controller; 70 MIPS core with integrated DSP and enhanced on-chip peripherals; motor control MCU | [description](http://www.microchip.com/wwwproducts/en/dsPIC33EP128MC504) |
| T120 | 1 |  | Quartz oscillator, 12 MHz |  |
| pot-3 | 1 |  | RDC506002A potentiometer; resistance 6 - 10 kOhm; used for sensing arm position | [description](https://web.archive.org/web/20160922083849/http://www.alps.com/prod/info/E/HTML/Sensor/Position/RDC50/RDC50_list.html) [datasheet](https://tech.alpsalpine.com/assets/products/catalog/rdc50.en.pdf) |

## Version P00954.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| HV232Q 4CM  | 1 |  | 3.3V CAN transciever | [datasheet](http://www.ti.com/lit/gpn/sn65hvd231q) |
| DRV8313 571C AQKP | 1 |  | 2.5A Three Phase Brushless DC Motor Driver (PWM Ctrl) | [description](http://www.ti.com/product/DRV8313) |
| T120 | 1 |  | Quartz oscillator, 12 MHz |  |
| pot-3 | 1 |  | RDC506002A potentiometer; resistance 6 - 10 kOhm; used for sensing arm position | [description](https://web.archive.org/web/20160922083849/http://www.alps.com/prod/info/E/HTML/Sensor/Position/RDC50/RDC50_list.html) [datasheet](https://tech.alpsalpine.com/assets/products/catalog/rdc50.en.pdf) |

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

The service pads marking and placement is identical to the [[Gimbal driver roll board|WM320 Gimbal driver roll]].

# Board view

Top of a Driver Pitch V4 board:

[![WM320 Gimbal driver pitch v4 top](P3X-photos/WM320-Gimbal-driver-pitch-boardv4a-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-pitch-boardv4a-top.png)

Bottom of the Driver Pitch V4 board:

[![WM320 Gimbal driver pitch v4 bottom](P3X-photos/WM320-Gimbal-driver-pitch-boardv4a-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-pitch-boardv4a-btm.png)

Bottom of another Driver Pitch V4 board:

[![WM320 Gimbal driver pitch v4 B bottom](P3X-photos/WM320-Gimbal-driver-pitch-boardv4b-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-pitch-boardv4b-btm.png)

Bottom of a P00954.05 board:

[![WM320 Gimbal driver pitch v5 bottom](P3X-photos/WM320-Gimbal-driver-pitch-boardv5-btm.png)](P3X-photos/WM320-Gimbal-driver-pitch-boardv5-btm.png)

View on the P00954.05 clean PCB (without components):

[![WM320 Gimbal driver roll pcb v4 top](P3X-photos/WM320-Gimbal-driver-pitch-pcbv4-top-mq.jpg)](P3X-photos/WM320-Gimbal-driver-pitch-pcbv4-top.png)

[![WM320 Gimbal driver roll pcb v4 bottom](P3X-photos/WM320-Gimbal-driver-pitch-pcbv4-btm-mq.jpg)](P3X-photos/WM320-Gimbal-driver-pitch-pcbv4-btm.png)

# Schematics

## Functional diagram

```mermaid
flowchart LR
    Gimbal-FFC-cable((FFC))-- CAN<br/>bus ---GDP-CAN-tx/rx[CAN<br/>tx/rx]
    subgraph Gimbal driver pitch
    GDP-CAN-tx/rx[CAN<br/>tx/rx]---GDP-uC[uC<br/>DSPIC33]
    GDP-Xlat(quartz<br/>oscillator)---GDP-uC
    subgraph BLDC IC / MOSFETs
    GDP-motor-mosfet-pair-a(2x<br/>n-MOS)
    GDP-motor-mosfet-pair-b(2x<br/>n-MOS)
    GDP-motor-mosfet-pair-c(2x<br/>n-MOS)
    GDP-half-bridge-driver-a[half-bridge<br/>driver]
    GDP-half-bridge-driver-b[half-bridge<br/>driver]
    GDP-half-bridge-driver-c[half-bridge<br/>driver]
    GDP-half-bridge-driver-a---GDP-motor-mosfet-pair-a
    GDP-half-bridge-driver-b---GDP-motor-mosfet-pair-b
    GDP-half-bridge-driver-c---GDP-motor-mosfet-pair-c
    end
    GDP-uC---GDP-half-bridge-driver-a
    GDP-uC---GDP-half-bridge-driver-b
    GDP-uC---GDP-half-bridge-driver-c
    GDP-uC---GDP-potentiometer
    GDP-potentiometer(potentiometer)
    end
    GDP-brushless-motor((pitch<br/>brushless<br/>motor))
    GDP-potentiometer-. shaft<br/>position .-GDP-brushless-motor
    GDP-motor-mosfet-pair-a---GDP-brushless-motor
    GDP-motor-mosfet-pair-b---GDP-brushless-motor
    GDP-motor-mosfet-pair-c---GDP-brushless-motor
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
