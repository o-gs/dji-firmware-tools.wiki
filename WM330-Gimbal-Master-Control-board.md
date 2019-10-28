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

Contains gimbal Main Controller Unit which sends commands to all arm motors and controls gimbal status. Also includes Inertial Measurement Unit which the MCU micro-controller uses to track camera position.

# Variants

The known variants are listed below.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01365.6 | First version. |
| P01365.10 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| MP66 | 1 |  | Inertial Measurement Unit |  |
| STM32F303 | 1 |  | Gimbal MCU |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| STM32F303 | [[m0400\|Firmware m0400]] | Gimbal master control; provides gimbal arm microcontrollers with proper signals to ensure stabilization and responsiveness to user commands. |

# External interfaces

The board contains three connectors:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P01365.6 board:

[![WM330 Camera Encoder board v1 A top](WM330-photos/WM330-Gimbal-Master-Control-boardv6a-top-mq.jpg)](WM330-photos/WM330-Gimbal-Master-Control-boardv6a-top.png)

Bottom of the P01365.6 board:

[![WM330 Camera Encoder board v1 A bottom](WM330-photos/WM330-Gimbal-Master-Control-boardv6a-btm-mq.jpg)](WM330-photos/WM330-Gimbal-Master-Control-boardv6a-btm.png)

Top of a P01365.10 board:

[![WM330 Camera Encoder board v1 A top](WM330-photos/WM330-Gimbal-Master-Control-boardv10a-top-mq.jpg)](WM330-photos/WM330-Gimbal-Master-Control-boardv10a-top.png)

Bottom of the P01365.10 board:

[![WM330 Camera Encoder board v1 A bottom](WM330-photos/WM330-Gimbal-Master-Control-boardv10a-btm-mq.jpg)](WM330-photos/WM330-Gimbal-Master-Control-boardv10a-btm.png)

# Schematics

No schematics available.
