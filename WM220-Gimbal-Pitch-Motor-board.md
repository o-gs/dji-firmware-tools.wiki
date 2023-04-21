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

The board contains motor driver of a gimbal arm as well as [Hall effect sensors](https://en.wikipedia.org/wiki/Hall_effect_sensor)
used to assert arm position in Dji Mavic gimbal.
The board receives PWM motor control signals and sends Hall sensors readings to [[Gimbal Sensor Control board|WM220 Gimbal Sensor Control board]].

# Variants

Only one version of the module is known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01786.12 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| MP6536 | 1 |  | 3-channel half-bridge driver | [datasheet](https://html.alldatasheet.com/html-pdf/1047753/MPS/MP6536/673/10/MP6536.html) |

# Programming

No programmable chips are on the board.

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P01786.12 board:

[![WM330 Gimbal Pitch Motor board v12 A top](WM220-photos/WM220-Gimbal-Pitch-Motor-boardv12a-top-mq.jpg)](WM220-photos/WM220-Gimbal-Pitch-Motor-boardv12a-top.png)

Bottom of the P01786.12 board:

[![WM330 Gimbal Pitch Motor board v12 A bottom](WM220-photos/WM220-Gimbal-Pitch-Motor-boardv12a-btm-mq.jpg)](WM220-photos/WM220-Gimbal-Pitch-Motor-boardv12a-btm.png)

# Schematics

No schematics available.
