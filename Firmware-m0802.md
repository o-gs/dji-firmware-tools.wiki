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

The firmware programs Vision Processing Unit which handles video analysis required for collision avoidance and intelligent functions (within Tello, it does everything the drone can do). Location of this chip:
- in WM220, Movidius MA2100A VPU; is on [[WM220 Core Board A]]
- in WM004, Movidius MA2155 VPU; is on [[WM004 Main Processing Core Board]]
- in other products, the location is unknown

# Purpose

When used for collision avoidance and intelligent flight, the chip has several cameras connected and uses them to assess distance to surrounding obstacles, with amount of cameras and their direction dependent on specific product.

Within WM004 the focus of this chip is different, as there it is used for flight control. That solution utilizes PWM outputs of the chip to control brushed motors, and the chip also acts as CMOS sensor driver.

# Versions

TODO

# Structure

The firmware comes in a Myriad 2 specific container, with magic FourCC identifier `MA2x`. Within other Myriad 2 firmware packages, such files typically have `mvcmd` extension. They are generated using `moviConvert` tool from _Myriad Development Kit_.

While typically `mvcmd` files are plaintext code and data, for DJI firmwares the content is encrypted.

# Boot process

No analysis of the booting procedure were performed.

# OS and Libraries

The DJI firmware does not seem to use any of high level frameworks prepared by Movidius, it goes with bare metal programming instead.

# Flashing

TODO

# Interfaces

TODO

