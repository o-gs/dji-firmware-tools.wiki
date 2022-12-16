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

The board merges together three modules:
* Visual Positioning System - receiving and interpreting data from bottom camera and ultrasonic sonar for flight stabilization.
* Intelligent Flight - using data from cameras for collision detection and object tracking.
* OFDM transceiver - receiving commands from Remote Controller, and transmitting telemetry data plus compressed video stream for FPV.

# Variants

The known variants are listed below.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P02144.07 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Leadcore LC1860 | 1 |  | Leadcore InnoPower LC1860; 6x ARM Cortex-A7 MPcore |  |
| SEC 637 B213 KMFJ20005A | 1 |  | Samsung KMFJ20005A-B213 533M; 4GB EMMC+4GB LPDDR3 |  |
| Myriad 2 | 1 |  |  |  |
| Lattice LCMXO3L-2100C-6BG256I | 1 |  | Lattice FPGA |  |
| LPC1549 | 1 |  |  |  |
| STM32F 103CBU6 GH24W 93 CHN 536 | 1 |  | Mainstream Performance line, ARM Cortex-M3 MCU with 128 Kbytes Flash, 72 MHz CPU, motor control, USB and CAN; Lightbridge MCU | [description](http://www.st.com/content/st_com/en/products/microcontrollers/stm32-32-bit-arm-cortex-mcus/stm32f1-series/stm32f103/stm32f103cb.html) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| LC1860 |  |  |
| Lattice LCMXO3L |  |  |
| STM32F103 | [[m0900\|Firmware m0900]] | Lightbridge MCU; configures and drives data encoder and WiMAX transceiver. |

# External interfaces

The board contains connectors:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| GND | Ground |
| TX | UART Transmit line of the LC1860 console |
| RX | UART Receive line of the LC1860 console |
| TODO |  |

# Board view

Top of a P02144.07 board:

[![WM331 Camera Encoder board v7 A top](WM331-photos/WM331-Receiver-Main-Processor-3-in-1-boardv7a-top-mq.jpg)](WM331-photos/WM331-Receiver-Main-Processor-3-in-1-boardv7a-top.png)

Bottom of the P02144.07 board:

[![WM331 Camera Encoder board v7 A bottom](WM331-photos/WM331-Receiver-Main-Processor-3-in-1-boardv7a-btm-mq.jpg)](WM331-photos/WM331-Receiver-Main-Processor-3-in-1-boardv7a-btm.png)

# Schematics

No schematics available.
