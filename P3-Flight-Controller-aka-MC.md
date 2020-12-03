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

Flight controller (also called Main Controller) board is soldered at the top of the ESC center board. Its CPU runs Real-Time Operating System which acquires readings from all sensors and sends control signals to motors ESC units.
The same controller board can be mounted on P3C, P3X and P3S esc center boards.

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01006.05 |  |

# Parts

## Version P01006.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| MP65 F404E1 L1343 | 1 |  | [Inertial measurement unit](https://en.wikipedia.org/wiki/Inertial_measurement_unit); MPU-6500 QFN Accelerometer gyroscope sensor | [description](https://www.invensense.com/products/motion-tracking/6-axis/mpu-6500/) |
| STM32F427IIH6 HPAAT VG KOR HP 528 | 1 |  | ARM Cortex-M4 core with DSP and FPU, 2 Mbytes Flash, 180 MHz CPU, ART Accelerator, Chrom-ART Accelerator, FMC with SDRAM | [description](http://www.st.com/en/microcontrollers/stm32f427ii.html) |
| MEAS M3710J 560702 BA03 | 1 | QFN-8 | MS5607-02BA03 barometer/pressure sensor, 10-1.2BAR | [datasheet](http://www.farnell.com/datasheets/1756127.pdf) |
| PA 5fA | 1 | 3x3 UDFN/WSON | Mini Linear Regultor; part used is DI AP7361ADJ, but it could also be TI TPS7A16; used to power uC and SD card slot | [DI datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) [TI description](http://www.ti.com/product/TPS7A16) |
| RC09 | 1 | SOT-5 | Buck Converter |  |
| 3E AH C | 1 | 8-pin | Atmel ATSHA204 CryptoAuthentication? |  |
| VS6 | 1 | SOT-3 | Unknown; part of IMU circuit |  |

## Version P01006.0? components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| MP65 V179C1 L1508 | 1 |  | [Inertial measurement unit](https://en.wikipedia.org/wiki/Inertial_measurement_unit); MPU-6500 QFN Accelerometer gyroscope sensor | [description](https://www.invensense.com/products/motion-tracking/6-axis/mpu-6500/) |
| STM32F427IIH6 | 1 |  | ARM Cortex-M4 core with DSP and FPU, 2 Mbytes Flash, 180 MHz CPU, ART Accelerator, Chrom-ART Accelerator, FMC with SDRAM | [description](http://www.st.com/en/microcontrollers/stm32f427ii.html) |
| MEAS M3710J 560702 BA03 | 1 | QFN-8 | TE Connectivity MS5607 Barometer/pressure sensor, 10-1.2BAR | [description](http://www.te.com/usa-en/product-CAT-BLPS0035.html) |

## Component level repair

See [[P3 Flight Controller aka MC repair]] for repair instructions of this board.

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| STM32F427IIH6 | [[m0305\|Firmware m0305]], [[m0306\|Firmware m0306]] | Flight controller (MC) programming, loader(05) and application(06). |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 21+20 pin edge pads | The pads are soldered directly to the ESC center board, providing power and communication with the rest of the drone. |
| 24-pin FFC con. | [Flex flat cable](https://en.wikipedia.org/wiki/Flexible_flat_cable) connector for the sensors mounted within the flight controller plastic case. |
| Molex micro-SD card slot | For inserting the SD-card for storing flight logs. This card only stores logs, any videos and photos are kept on another SD-card, within gimbal. Old logs are automatically removed to make place for new ones. The card slot latch is glued with silicon. It is possible to control the card content by DUML commands. |

# Service interfaces

The following service pads exist on this board:

| Marking | Overview |
| ------- | ---------------------- |
| 5V      | Stabilized 5V from regulator on ESC Center board. |
| GND     | Ground for 5V line (common with other grounds). |
| U7_TX   | Serial interface for API connector on ESC Center Board, transmit line. |
| U7_RX   | Serial interface for API connector on ESC Center Board, receive line. |
| 3V3A    | Stabilized 3.3V from on-board RC09 regulator. |
| U3_TX   | Serial interface for ESC communication, transmit line. |
| U3_RX   | Serial interface for ESC communication, receive line. |
| CAN1_T  | CAN interface, transmit line. |
| CAN1_R  | CAN interface, receive line. |
| GND     |  |
| SWCLK   |  |
| SWDIO   |  |
| BOOT0   | The BOOT0 pin of the MCU. This allows booting from system memory (factory-programmed ROM), and re-programming STM32F427 through serial interface. The system memory boot is locked in Readout Protection Lv2 (which is activated in un-tampered products). |
| PB10    |  |
| PB11    |  |
| DAC_OUT |  |
| VCC3V3  | Stabilized 3.3V from on-board TPS7A16 regulator. |
| GND     | Ground for 3.3V line (common with other grounds). |
| VCC3V6  | Stabilized 3.6V from regulator on ESC Center board. |
| GND     | Ground for 3.6V line (common with other grounds). |

# Board view

Top of a P01006.05 board soldered on P3X:

[![P3X Flight Controller aka MC board v5 top](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5b-top-mq.jpg)](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5b-top.png)

Bottom of the P01006.05 board soldered on P3X:

[![P3X Flight Controller aka MC board v5 bottom](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5b-btm-mq.jpg)](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5b-btm.png)

Top of a P01006.05 board soldered on P3C:

[![P3C Flight Controller aka MC board v5 top](P3C-photos/P3C-Flight-Controller-aka-MC-boardv5a-top-mq.jpg)](P3C-photos/P3C-Flight-Controller-aka-MC-boardv5a-top.png)

Bottom of the P01006.05 board soldered on P3C:

[![P3C Flight Controller aka MC board v5 bottom](P3C-photos/P3C-Flight-Controller-aka-MC-boardv5a-btm-mq.jpg)](P3C-photos/P3C-Flight-Controller-aka-MC-boardv5a-btm.png)

Top of a P01006.05 board with black resin scrubbed out:

[![P3X Flight Controller aka MC board v5 C top](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5c-top-mq.jpg)](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5c-top.png)

Top of a second P01006.05 board with black resin removed:

[![P3X Flight Controller aka MC board v5 D top](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5d-top-mq.jpg)](P3X-photos/P3X-Flight-Controller-aka-MC-boardv5d-top.png)

IMU board above a P01006.05 board soldered on P3C:

[![P3C IMU board vX top](P3C-photos/P3C-Flight-Controller-aka-MC-IMU-boardvXa-mq.jpg)](P3C-photos/P3C-Flight-Controller-aka-MC-IMU-boardvXa.png)

Another IMU board board from P3C:

[![P3C IMU board vX instance B top](P3C-photos/P3C-Flight-Controller-aka-MC-IMU-boardvXb-mq.jpg)](P3C-photos/P3C-Flight-Controller-aka-MC-IMU-boardvXb.png)

# Schematics

The following schematics were made by enthusiasts:
* [Phantom 3 Pro Overview (simplified schematic) - KiCad/PDF](https://github.com/mefistotelis/dji-hardware-schematics/blob/master/phantom_3_pro_overview/phantom_3_pro_overview.pdf)
* [Phantom 3 Flight Control Board Schematic - KiCad/PDF](https://github.com/mefistotelis/dji-hardware-schematics/blob/master/phantom_3_pro_flight_ctrl_board/phantom_3_pro_flight_ctrl_board.pdf)
