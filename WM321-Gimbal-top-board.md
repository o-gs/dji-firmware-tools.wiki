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

The top gimbal board is responsible for transmitting video for live FPV feed, which was previously prepared and compressed by [[Camera encoder board|WM321 Camera encoder board]]. It also controls the gimbal.

# Variants

There are multiple versions of the board.

| Marking            | Overview |
| ------------------ | ---------------------- |
| P01117.T4          |  |

# Parts

## Version P01117.T4 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| STM32F407 | 1 |  |  |  |
| DSPIC32 | 1 |  |  |  |
| Artheros AR9342 | 1 |  |  |  |
| CON 1-35 2-34 | 1 | SMD |  Omron XF2B-3545-31A; Flat Film Cable Connector | [datasheet](https://omronfs.omron.com/en_US/ecb/products/pdf/en-xf2b.pdf) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DSPIC33 | [[gimbal arm Firmware\|Firmware DSPIC33 gimbal arm]] | Gimbal yaw control; reads yaw arm position [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) and supplies control signal to the motor driver circuit. Pre-programmed and not included in firmware updates. |
| STM32F407 | [[m0400\|Firmware m0400]] | Gimbal master control; provides gimbal arm microcontrollers with proper signals to ensure stabilization and responsiveness to user commands. |
| AR9342 | [[m0700\|Firmware m0700]] |  |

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
