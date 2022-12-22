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

The board contains gimbal controller and Camera Sensor interface within Dji Mavic. It is a hub for
all signals going to and from the Gimbal and [[Camera Sensor|WM220 Camera Sensor board]].

# Variants

Only one version of the module is known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01793.10 | The first version. |
| P01793.11 |  |
| P01793.12 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| STM32F303CBT6 GH26R CHN GH1001 | 1 | UFBGA | Arm Cortex-M4 32-bit MCU; for gimbal master control | [description](https://www.st.com/content/st_com/en/products/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus/stm32-mainstream-mcus/stm32f3-series/stm32f303/stm32f303cb.html) |
| PA 7CA / PA 6JA | 2 | 3x3 UDFN/WSON | Mini Linear Regulator, DI AP7361ADJ; used to power uC and SD card slot | [datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) |
| N24.0 R11 SC067A | 1 |  |  |  |
| T120 PwA9 | 1 | 4-lead SMD 3225 | Quartz oscillator, 12MHz |  |
| W1A 56 | 1 | 3-pin SOT-23 | PMBT3904 NPN switching transistor | [description](https://www.nexperia.com/products/automotive-qualified-products-aec-q100-q101/automotive-bipolar-transistors/general-purpose-bipolar-transistors/switching-transistors-single-double/PMBT3904.html) |
| AEUG | 1 | 8-pin SOT-23 | Buck converter |  |
| AEKF | 1 | 8-pin SOT-23 | Maxim MAX3051EKA+T 1Mbps, Low-Supply-Current CAN Transceiver | [datasheet](https://datasheets.maximintegrated.com/en/ds/MAX3051.pdf) |
| 34-pin FPC CON | 1 | 34-pin 8.7x2.2 | LANRUISI 2x17pin male connector, 0.4 mm pitch; Flexible Printed Circuit Connector, for core board |  |
| 24-pin FPC CON | 1 | 24-pin 6.7x2.2 | LANRUISI 2x12pin male connector, 0.4 mm pitch; Flexible Printed Circuit Connector, for core board |  |
| 34-pin FPC CON | 1 | 34-pin 9.4x2.2 | LANRUISI 2x17pin female connector, 0.4 mm pitch; Flexible Printed Circuit Connector |  |
| 24-pin FPC CON | 2 | 24-pin | 2x12pin female connector, 0.4 mm pitch; Flexible Printed Circuit Connector |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| STM32F303 | [[m0400\|Firmware m0400]] | Gimbal master control; provides gimbal arm micro-controllers with proper signals to ensure stabilization and responsiveness to user commands. |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 3V6 |  |
| GPIO1 |  |
| GPIO2 |  |
| H1_YAW |  |
| H2_YAW |  |
| H1_PITCH |  |
| INT |  |
| SCK |  |
| MISO |  |
| MOSI |  |
| A3 |  |
| B3 |  |
| C3 |  |
| C_N |  |
| H1_ROLL |  |
| H2_ROLL |  |
| A1 |  |
| B1 |  |
| C1 |  |
| A2 |  |
| B2 |  |
| C2 |  |
| B_N |  |
| GND |  |
| IVA |  |
| A_N |  |
| 3V3_M |  |
| TX |  |
| RX |  |
| LUB |  |
| CS1 |  |
| 26M |  |
| CLK |  |
| PGND |  |
| VBAT |  |
| PITCH |  |
| SWCLK | JTAG test clock / Serial Wire Debug Clock |
| SWDIO | JTAG test mode selection / Serial Wire Debug I/O |
| TX1 |  |
| RX1 |  |
| GND |  |

# Board view

Top of a P01793.10 board:

[![WM330 Gimbal Sensor Control board v10 A top](WM220-photos/WM220-Gimbal-Sensor-Control-boardv10a-top-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv10a-top.png)

Bottom of the P01793.10 board:

[![WM330 Gimbal Sensor Control board v10 A bottom](WM220-photos/WM220-Gimbal-Sensor-Control-boardv10a-btm-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv10a-btm.png)

Top of a P01793.11 board:

[![WM330 Gimbal Sensor Control board v11 A top](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11a-top-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11a-top.png)

Bottom of the P01793.11 board:

[![WM330 Gimbal Sensor Control board v11 A bottom](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11a-btm-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11a-btm.png)

Top of another P01793.11 board:

[![WM330 Gimbal Sensor Control board v11 B top](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11b-top-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11b-top.png)

Bottom of the P01793.11 board:

[![WM330 Gimbal Sensor Control board v11 B bottom](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11b-btm-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv11b-btm.png)

Top of a P01793.12 board:

[![WM330 Gimbal Sensor Control board v12 A top](WM220-photos/WM220-Gimbal-Sensor-Control-boardv12a-top-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv12a-top.png)

Bottom of the P01793.12 board:

[![WM330 Gimbal Sensor Control board v12 A bottom](WM220-photos/WM220-Gimbal-Sensor-Control-boardv12a-btm-mq.jpg)](WM220-photos/WM220-Gimbal-Sensor-Control-boardv12a-btm.png)

# Schematics

The following schematics were made by enthusiasts:
* [Mavic Pro Gimbal Control board Schematic - KiCad/PDF](https://github.com/o-gs/dji-hardware-schematics/tree/master/mavic_pro_gimbal_ctrl_board)
