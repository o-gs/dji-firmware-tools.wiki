### Table of Contents
[Target](#target)  
[Purpose](#purpose)  
[Versions](#versions)  
[Structure](#structure)  
[OS and Libraries](#os-and-libraries)  
[Flashing](#flashing)  
[Interfaces](#interfaces)  

# Target

The firmware programs Vision Processing Unit which handles video analysis required for collision avoidance and intelligent functions. Location of this chip:
- in WM220, Movidius MA2100A VPU; is on [[WM220 Core Board A]]
- in WM004, Movidius MA2155 VPU; is on [[WM004 Main Processing Core Board]]
- in other products, the location is unknown

# Purpose

TODO

# Versions

TODO

# Structure

The firmware comes in a Myriad 2 specific container, with magic FourCC identifier `MA2x`. The content is encrypted.

# OS and Libraries

The DJI firmware does not seem to use any of high level frameworks prepared by Movidius, it goes with bare metal programming instead.

# Flashing

TODO

# Interfaces

TODO

