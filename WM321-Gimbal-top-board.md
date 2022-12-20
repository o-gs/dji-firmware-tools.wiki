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

The top gimbal board is responsible for transmitting video for live FPV feed, which was previously prepared and compressed by [[Camera encoder board|WM321 Camera encoder board]]. It also controls the gimbal, and contains first of 3 gimbal motor drivers.

# Variants

There are multiple versions of the board.

| Marking            | Overview |
| ------------------ | ---------------------- |
| P01117.T4          |  |

# Parts

## Version P01117.T4 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| STM32F407 | 1 |  | High-performance foundation line, ARM Cortex-M4 core with DSP and FPU, 1 Mbyte Flash, 168 MHz CPU, ART Accelerator, Ethernet, FSMC | [description](http://www.st.com/content/st_com/en/products/microcontrollers/stm32-32-bit-arm-cortex-mcus/stm32-high-performance-mcus/stm32f4-series/stm32f407-417/stm32f407ig.html) |
| DSPIC32 | 1 |  | digital signal controller; 70 MIPS core with integrated DSP and enhanced on-chip peripherals; motor control MCU | [description](http://www.microchip.com/wwwproducts/en/dsPIC33EP128MC504) |
| Micron 5GM12 D9NLC D8VC | 1 | 60-ball FBGA | MT46V16M16CY-5B:M Automotive DDR SDRAM, 4 Meg x 16 x 4 banks | [description](https://www.micron.com/parts/dram/ddr-sdram/mt46v16m16cy-5b-ait) |
| Atheros AR9312 8B1A | 1 |  |  |  |
| Winbond 25Q64FVSIG 1452 | 1 |  | 64MBit Serial NOR Flash Memory | [description](http://www.winbond.com/hq/product/code-storage-flash-memory/serial-nor-flash/?__locale=en&partNo=W25Q64FV) |
| SiGe 2565T 510GR | 2 |  |  |  |
| SKY2 5405 | 2 |  |  |  |
| SKY 3348 | 2 |  |  |  |
| 2Fx | 2 |  |  |  |
| AEUF | 1 | 8-pin SOT-23 | MAX6370KA+ Pin-Selectable Watchdog Timer | [datasheet](https://datasheets.maximintegrated.com/en/ds/MAX6369-MAX6374.pdf) |
| OFW | 2 | 10-lead 2x1.5 UQFN-4141 | TI TS3USB221A-Q1 480 Mbps 1:2 Multiplexer/Demultiplexer Switch | [description](http://www.ti.com/product/TS3USB221A-Q1) |
| AEKF | 2 | 8-pin SOT-23 | Maxim MAX3051EKA+T IC TXRX CAN 1MBPS | [datasheet](https://datasheets.maximintegrated.com/en/ds/MAX3051.pdf) |
| T120 MhNK | 2 | 4-lead SMD 3225 | Quartz oscillator, 12 MHz |  |
| T400 UaB0 | 1 | 4-lead SMD 3225 | Quartz oscillator, 40 MHz |  |
| 316BCG M48845 | 1 | 8-pin 5x4.4 SOIC | MLX90316 Triaxis rotary position sensor; reads position of the magnet encoder ring on yaw motor shaft | [decription](https://www.melexis.com/en/product/MLX90316/Absolute-Rotary-Position-Sensor-IC) |
| CON 1-35 2-34 | 1 | SMD |  Omron XF2B-3545-31A; [Flat Flex Cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) [ZIF](https://en.wikipedia.org/wiki/Zero_insertion_force) Connector | [datasheet](https://omronfs.omron.com/en_US/ecb/products/pdf/en-xf2b.pdf) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DSPIC33 | [[gimbal arm Firmware\|Firmware DSPIC33 gimbal arm]] | Gimbal yaw control; reads yaw arm position [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) and supplies control signal to the motor driver circuit. Pre-programmed and not included in firmware updates. |
| STM32F407 | [[m0400\|Firmware m0400]] | Gimbal master control; provides gimbal arm microcontrollers with proper signals to ensure stabilization and responsiveness to user commands. |
| AR9312 | [[m0700\|Firmware m0700]] | Creates Wi-Fi hosts. Transfers video feed and data packets between the drone and connected client. |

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

Top of a P01117.T4 board:

[![WM321 Gimbal top board v4 A top](P3C-photos/WM321-Gimbal-top-boardv4a-top-mq.jpg)](P3C-photos/WM321-Gimbal-top-boardv4a-top.png)

Bottom of the P01117.T4 board:

[![WM321 Gimbal top board v4 A bottom](P3C-photos/WM321-Gimbal-top-boardv4a-btm-mq.jpg)](P3C-photos/WM321-Gimbal-top-boardv4a-btm.png)

Top of another P01117.T4 board:

[![WM321 Gimbal top board v4 B top](P3C-photos/WM321-Gimbal-top-boardv4b-top-mq.jpg)](P3C-photos/WM321-Gimbal-top-boardv4b-top.png)

Bottom of the P01117.T4 board:

[![WM321 Gimbal top board v4 B bottom](P3C-photos/WM321-Gimbal-top-boardv4b-btm-mq.jpg)](P3C-photos/WM321-Gimbal-top-boardv4b-btm.png)

Bottom of an unknown P01117 board, with gimbal arm circuit changed:

[![WM321 Gimbal top board vX bottom](P3C-photos/WM321-Gimbal-top-boardvXa-btm-mq.jpg)](P3C-photos/WM321-Gimbal-top-boardvXa-btm.png)

# Schematics

No schematics available.
