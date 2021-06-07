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

The Camera sensor board contains a 12MPx CMOS sensor and SD-card slot for storing video or photos.

# Variants

The known variants are listed below.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01036.02 | Used in original Phantom 3 Std |
| P01036.06 | Used in Phantom 3 SE |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
|  | 1 |  | Camera sensor |  |
| WE245 TI 54K A0JP | 1 |  | SN74AVC8T245 8-Bit Dual-Supply Bus Transceiver With Configurable Voltage Translation and 3-State Outputs | [description](http://www.ti.com/product/SN74AVC8T245) |
| 25R2 | 2 | 5-lead |  |  |
| CEG 401 CKE9 | 1 | VSON-10 | TI TPS74701 500-mA Low-Dropout Linear Regulator With Programmable Soft-Start | [description](http://www.ti.com/product/TPS74701#) |
| M160A 15191 607AA | 1 |  | MAX21100 6-axis MEMS digital gyro + accelerometer | [guide](https://www.maximintegrated.com/en/app-notes/index.mvp/id/6192) [datasheet](https://datasheets.maximintegrated.com/en/ds/MAX21100.pdf) |
| MP66 923LA1 L1650 | 1 |  | MPU-6600 InvenSense accelerometer/gyroscope device (very similar to MPU-6500) | [MPU-6500 datasheet](http://3cfeqx1hf82y3xcoull08ihx-wpengine.netdna-ssl.com/wp-content/uploads/2020/06/PS-MPU-6500A-01-v1.3.pdf) |

# Programming

No programmable components exist on the board.

# External interfaces

The board contains one connector:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P01036.02 board:

[![WM321 Gimbal sensor board v2 A top](P3C-photos/WM321-Camera-sensor-boardv2a-top-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv2a-top.png)

Bottom of the P01036.02 board:

[![WM321 Gimbal sensor board v2 A bottom](P3C-photos/WM321-Camera-sensor-boardv2a-btm-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv2a-btm.png)

Top of another P01036.02 board:

[![WM321 Gimbal sensor board v2 B top](P3C-photos/WM321-Camera-sensor-boardv2b-top-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv2b-top.png)

Bottom of the P01036.02 board:

[![WM321 Gimbal sensor board v2 B bottom](P3C-photos/WM321-Camera-sensor-boardv2b-btm-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv2b-btm.png)

Top of P01036.06 board:

[![WM321 Gimbal sensor board v6 A top](P3C-photos/WM321-Camera-sensor-boardv6a-top-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv6a-top.png)

Bottom of the P01036.06 board:

[![WM321 Gimbal sensor board v6 A bottom](P3C-photos/WM321-Camera-sensor-boardv6a-btm-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv6a-btm.png)

Bottom of an unknown board, probably another P01036.06:

[![WM321 Gimbal sensor board v3 A bottom](P3C-photos/WM321-Camera-sensor-boardv3a-btm-mq.jpg)](P3C-photos/WM321-Camera-sensor-boardv3a-btm.png)

# Schematics

No schematics available.
