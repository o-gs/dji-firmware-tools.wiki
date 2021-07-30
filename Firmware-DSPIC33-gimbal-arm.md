### Table of Contents
[Target](#target)  
[Purpose](#purpose)  
[Versions](#versions)  
[Structure](#structure)  
[Boot process](#boot-process)  
[OS and Libraries](#os-and-libraries)  
[Flashing](#flashing)  
[Interfaces](#interfaces)  

# Target

The firmware has 3 variants, of which each programs specific DSPIC33 microcontroller. Location of these chips:
* in P3X and P3S they are on [[Gimbal top board|WM320 Gimbal top board]], [[Gimbal driver pitch|WM320 Gimbal driver pitch]] and [[Gimbal driver roll|WM320 Gimbal driver roll]]
* in other products, it is on their respective gimbal boards

# Purpose

The firmware is responsible of controlling a single arm of the gimbal. It reads arm position [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) and receives commands from the gimbal control MCU. Based on this data it supplies control signal to the arm motor driver circuit.

# Versions

The firmware comes in 3 variants, which are most likely identical besides arm identification data: there is yaw, pitch and roll variant.

There is no information about versions of the firmware.

# Structure

No analysis of the firmware content were performed.

# Boot process

No analysis of the booting procedure were performed.

# OS and Libraries

No analysis of the firmware content were performed.

# Flashing

TODO

# Interfaces

TODO
