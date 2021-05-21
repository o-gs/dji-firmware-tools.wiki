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

The MR1S radio transmitter contains all vital elements on one board. The board receives state of control sticks and switches (some of which have their own boards), then transmits the control signal. It also receives the video signal and telemetry from the drone and provides USB and WiFi interface for reading the data and reconfiguring the drone from a mobile device.

# Variants

Known variants of the RC are below.

| Marking | Overview |
| ------- | ---------------------- |
| MR1SD25 | Version with CE certification, for EU countries. |
| MR1SS5  | Version with FCC certification, for US but also used for most non-EU countries. |

Variants of the board itself:

| Marking | Overview |
| ------- | ---------------------- |
| PP001219.06 |  |

# Parts

## Version PP001219.06 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| H1A | 3 | 3-pin SOT-23 |  |  |
| 2F 5 | 2 | 3-pin SOT-23 |  |  |
| 8205B | 2 | 6-pin SOT-23 |  |  |
| HYDZ | 1 |  | piezoelectric buzzer |  |
| A93? | 1 | 5-pin SOT-23 |  |  |
| qHAZE | 1 | 5-pin SOT-23 |  |  |
| SJ7JH | 1 | 6-pin SOT-23 |  |  |
| ?407. | 1 | 3-pin SOT-23 |  |  |
| K38 G5 | 2 | 3-pin SOT-23 |  |  |
| BQ24259 TI 788 A84P | 1 | 24-pin QFN-6666 | I2C controlled 2A single cell USB NVDC-1 charger with adjustable voltage USB OTG | [description](https://www.ti.com/product/BQ24259) |
| ESMT M14D5121632A AZK1 -2.5B P89HY 838 | 1 | BGA |  |  |
| Atheros AR9342-DL3A FK9016CJ 1901 TAIWAN | 1 | QFN | AR9003 family, Highly-Integrated and Feature-Rich IEEE 802.11n 2x2 2.4/5 GHz Premium SoC for Advanced WLAN Platforms | [similar datasheet](https://www.alldatasheet.com/datasheet-pdf/pdf/1132434/ETC2/AR9344.html) |
| 213 GAD | 1 | 6-pin DFN-33 |  |  |
| 22E CAB | 1 | 6-pin DFN-33 |  |  |
| 790 CAZ | 1 | 8-pin DFN-44 |  |  |
| .17 | 1 | 4-pin DFN-22 |  |  |
| BN40.0 D939 | 1 | 4-pin DFN-22 | quartz oscillator |  |
| FS250084 F2TFJT1820 | 1 | 8-pin SOP-8 |  |  |
| SKY 746 2N01C | 1 | 16-pin QFN-4444 | high frequency amplifier used in FCC version |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| AR9342 |  |  |
| BQ24259 |  |  |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a PP001219.06 board from MR1SD25 remote controller:

[![MR1SD25 Main board v6 A top](WM160-photos/MR1SD25-Main-boardv6a-top-mq.jpg)](WM160-photos/MR1SD25-Main-boardv6a-top.png)

Bottom of the PP001219.06 board:

[![MR1SD25 Main board v6 A btm](WM160-photos/MR1SD25-Main-boardv6a-btm-mq.jpg)](WM160-photos/MR1SD25-Main-boardv6a-btm.png)

# Schematics

No schematics available.
