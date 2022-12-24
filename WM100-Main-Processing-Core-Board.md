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

The board contains all processing units of Spark. It contains Flight Controller, but also sensors processing and VPS, plus the main video and FPV pipeline, gimbal driver and arm motor drivers, and radio transceiver too.

# Variants

Several versions of the module are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P02110.09 | The first version. |
| P02960.01 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| B025700 TI 718 A3Y2 | 1 |  |  |  |
| BGTAE FDMC 6679AZ | 1 |  |  |  |
| 17578 TI 72E ME4E | 4 |  |  |  |
| SKY85809 708TV 1708 MY | 1 | QFN 4x3 | WLAN RF front-end module; provides functionality of a power amplifier, filtering, power detector, transmit/receive (T/R) switch, diplexer, and associated matching | [description](https://www.skyworksinc.com/en/Products/Front-end-Modules/SKY85809-11) |
| Atheros AR1021X-CL3D FK70334K 1703 Taiwan | 1 |  | Long Range 802.11A/N USB WiFi Module; dual-band 2.45 and 5.8 GHz, 2x2 MMIO |  |
| R010 | 1 |  | Current sense resistor |  |
| Leadcore LC1860C T2F2 1217 D23 TPC914.00 | 1 |  | Quad-core 1.5GHz ARM Cortex-A7 SoC with Mali-T628 GPU and LTE Cat 4 baseband modem |  |
| Leadcore LC1160 S2F2 1017 300 HAK235 | 1 |  | Power Management Unit and Audio codec, which meets LC1860 requirements |  |
| TSSF649 | 1 |  |  |  |
| T120 MEGT | 3 | 4-lead SMD 3225 | Quartz oscillator, 12MHz |  |
| GL850H OMA0111 7105861 | 1 | 64-Pin LQFP | Genesys Logic GL850, USB 2.0 4-port HUB Controller | [description](https://web.archive.org/web/20040604102707/http://www.genesyslogic.com/econtents/product02.asp?minicidx=5&lastcidx=11&SN=56) |
| Movidius MA2155 704-C1 532T | 1 | VF2BGA225 | Movidius Myriad VPU, 600MHz, PWM outputs; controls all cameras and intelligent functions of the drone | [description](https://ark.intel.com/content/www/us/en/ark/products/204771/intel-movidius-myriad-2-vision-processing-unit-1gb.html) |
| T4 | 1 |  |  |  |
| Micron 7GA98 JWB30 NH21 | 1 | FBGA221 | Micron MT29TZZZ4D4BKERL, 4GB eMMC and 4Gb LPDDR3; used as RAM and storage for LC1860C | [description](https://www.micron.com/products/multichip-packages/emmc-based-mcp/part-catalog/mt29tzzz4d4bkerl-125-w) |
| 26A0 711X | 1 |  |  |  |
| V5 IIIO | 4 |  |  |  |
| STM32F303 C8TB GH22Z 90 CHN GH 707 | 1 | UFBGA | Arm Cortex-M4 32-bit MCU; for gimbal master control | [description](https://www.st.com/content/st_com/en/products/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus/stm32-mainstream-mcus/stm32f3-series/stm32f303/stm32f303cb.html) |
| MPS1711 MP6536 H177542 | 2 |  | 3-channel half-bridge driver for 3-phase brushless motor |  |
| 7C AQ C | 1 | 8-lead | Atmel ATSHA204 CryptoAuthentication |  |
| K7K E2 | 1 |  |  |  |
| Atmel ATSAME70Q21 CN 1703C AF72VA ARM | 1 |  | ARM Cortex-M7 CPU; up to 300MHz, 16Kb ICache and DCache with ECC, Single- and double-precision FPU, Memory Protection Unit, DSP and Thumb-2 Instructions; used as flight controller | [description](https://www.microchip.com/wwwproducts/en/ATSAME70Q21) |
| X1FA 3N | 1 |  |  |  |
| X0KX 12 | 1 |  |  |  |
| AEUG | 2 |  |  |  |
| AEUH | 4 |  |  |  |
| PA 7CA | 1 | 3x3 UDFN/WSON | Mini Linear Regulator, DI AP7361ADJ | [DI datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) |
| 2.2 | 2 |  | Inductor for Switching Regulator |  |
| 2R2 1702 | 1 |  | Inductor for Switching Regulator |  |
| T4 | 3 |  |  |  |
| K7K E4 | 1 |  |  |  |
| T400 EC7Q | 1 |  |  |  |
| OAK 1R | 3 |  |  |  |
| V5 IIIO | 7 |  |  |  |
| VN IIIO | 1 |  |  |  |
| BR | 2 |  |  |  |
| ZZ | 8 |  |  |  |
| H141 | 1 |  |  |  |
| K7K E4 | 1 |  |  |  |
| C708 | 1 |  |  |  |
| 1R0 | 1 |  | Inductor for Switching Regulator |  |
| ATO G38 246 | 1 |  |  |  |
| X1 | 1 |  |  |  |

# Programming

| Chips | Firmware | Description |
| ----- | -------- | ----------- |
| ATSAME70Q21 | [[m0305\|Firmware m0305]], [[m0306\|Firmware m0306]] | Flight controller (MC) programming, loader(05) and application(06). |
| LC1860C | m0801, but see [[m0901\|Firmware m0901]] | Radio communication and control of intelligent flight functions. The module identifier is m0801, but in later platforms was renamed to m0901. |
| MA2100A | [[m0802\|Firmware m0802]] | Collision avoidance and sensory support for intelligent flight functions. |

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

Top of a P02110.09 board:

[![WM100 Main Processing Core board v9 A top](WM100-photos/WM100-Main-Processing-Core-boardv9a-top-mq.jpg)](WM100-photos/WM100-Main-Processing-Core-boardv9a-top.png)

Bottom of the P02110.09 board:

[![WM100 Main Processing Core board v9 A bottom](WM100-photos/WM100-Main-Processing-Core-boardv9a-btm-mq.jpg)](WM100-photos/WM100-Main-Processing-Core-boardv9a-btm.png)

Top of a P02960.01 board, with salty water damage:

[![WM100 Main Processing Core board v1 A top](WM100-photos/WM100-Main-Processing-Core-boardv1a-top-mq.jpg)](WM100-photos/WM100-Main-Processing-Core-boardv1a-top.png)

Bottom of the P02960.01 board:

[![WM100 Main Processing Core board v1 A bottom](WM100-photos/WM100-Main-Processing-Core-boardv1a-btm-mq.jpg)](WM100-photos/WM100-Main-Processing-Core-boardv1a-btm.png)

# Schematics

## Functional diagram - Video feed transmission

```mermaid
flowchart LR
    Gimbal-FFC-cable((FFC to<br/>Gimbal))
    Gimbal-FFC-cable== image<br/>sensor<br/>data ====Processing-SoC
    subgraph Core Board A
    Processing-SoC[LC1860C SoC<br/>Quad-core<br/>ARM Cortex-A7]
    Encoder-CryptoAuth[ATSHA204<br/>Crypto<br/>Auth]
    Processing-SoC== high bit rate<br/>video & photo ===Ambarella-SD-Slot(SD-card slot)
    Encoder-CryptoAuth---Processing-SoC
    Processing-SoC== low bit rate<br/>video stream ===Wifi-Transceiver
    Processing-SoC-- DUML<br/>packets ---Wifi-Transceiver
    Ambarella-SD-Card[SD-card]
    Ambarella-SD-Slot---Ambarella-SD-Card
    subgraph Wifi transceiver block
    Wifi-Transceiver[AR1021X<br/>802.11A/N<br/>dual-band<br/>WiFi Module]
    Wifi-Transceiver===RF-Frontend-A[SKY85809<br/>WLAN RF<br/>front-end]
    Wifi-Transceiver===RF-Frontend-B[SKY85809<br/>WLAN RF<br/>front-end]
    end
    end
    Antenna-A1((Ant))
    Antenna-B1((Ant))
    RF-Frontend-A---Antenna-A1
    RF-Frontend-B---Antenna-B1
```

Thick lines present propagation of video data. The video comes from [[sensor board|WM100 Camera sensor board]]
through Flex Film Cable. The sensor data goes to LC1860C, which is the central SoC for main
camera video data processing. It applies proper filtering to the data, then
generates two streams out of it - high bandwidth stream is H.274 compressed and written to
SD-card (if recording), low bandwidth stream is sent to AR1021X Wifi chip for radio transmission
to the RC.

The antennas can also receive DUML packets from the RC, in which case the input RF signal is
amplified through RF frontend and received through AR1021X. The DUML packets are then routed
to other modules of the drone.

## Functional diagram - Intelligent functions

```mermaid
flowchart LR
    FFC-Sensors-Down((FFC<br/>to Down<br/>Cameras))
    FFC-Sensors-Forward((FFC to<br/>Forward<br/>Cameras))
    FFC-Sensors-Down---Movidius-SoC
    FFC-Sensors-Forward---Movidius-SoC
    subgraph Core Board A
    Processing-SoC[LC1860C SoC<br/>Quad-core<br/>ARM Cortex-A7]
    Inteligent-FPGA[LCMXO2 FPGA<br/>1280 LUT]
    Inteligent-FPGA---Inteligent-Xlat(quartz<br/>oscillator)
    Processing-SoC----Inteligent-FPGA
    Movidius-SoC[MA2100A SoC<br/>Myriad VPU]
    Movidius-SoC---Movidius-Xlat(quartz<br/>oscillator)
    Processing-PMU[LC1160 PMU<br/>for Leadcore]
    Movidius-SoC----Processing-SoC
    Processing-PMU---Processing-SoC
    Processing-SoC---Processing-RAM-EMMC[4GB eMMC<br/>4GB lpDDR3]
    Processing-Xlat(quartz<br/>oscillator)---Processing-SoC
    subgraph Camera Encoder block
    Ambarella-SoC[Ambarella A9<br/>Camera SoC<br/>2x ARM and DSP]
    end
    Encoder-CryptoAuth[ATSHA204<br/>Crypto<br/>Auth]
    Ambarella-SoC---Encoder-CryptoAuth
    Ambarella-SoC== low bit rate<br/>video stream ====Processing-SoC
    Encoder-CryptoAuth---Processing-SoC
    Processing-SoC----TOF-Driver
    subgraph Ultrasonic Sonar block
    TOF-Driver[M058ZDN uC<br/>ToF driver<br/>ARM Cortex-M0]
    TOF-Driver-Xlat(quartz<br/>oscillator)
    TOF-Comparator[Comparator]
    TOF-Spk((SPK))
    TOF-Mic((MIC))
    TOF-Out-Switch(Output<br/>switches)
    TOF-Inp-Amp[Input<br/>amps]
    TOF-Out-Switch---TOF-Spk
    TOF-Comparator---TOF-Inp-Amp
    TOF-Comparator---TOF-Out-Switch
    TOF-Inp-Amp---TOF-Mic
    TOF-Driver---TOF-Comparator
    TOF-Driver---TOF-Out-Switch
    TOF-Driver-Xlat---TOF-Driver
    end
    end
    FFC-Flight-Control((FFC<br/>to Flight<br/>Control))
    Processing-SoC--------FFC-Flight-Control
```

## Hardware schematics

No schematics available.
