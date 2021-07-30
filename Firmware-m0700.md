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

The module programs a Wi-Fi controller chip. Location of this chip:
- in P3C, it is on [[WM321 Gimbal top board]]
- in other products, the location is unknown

# Purpose

The Wi-Fi controller acts as a host, allowing clients to connect to it. A connected client can receive live feed viseo from the drone, and exchange DUML packets, including telemetry data and control commands.

# Versions

Below are known version of the module.

| Marking | Packages | Timestamp | Overview |
| ------- | -------- | --------- | -------- |
| TODO |  |  |  |

# Structure

TODO

# Boot process

No analysis of the booting procedure were performed.

# OS and Libraries

The module uses [OpenWRT](https://openwrt.org/) as its firmware, with additional code which makes it transfer video feed and data.

# Flashing

The OpenWRT project is the best place for finding flashing information for specific Wi-Fi chips:
- [info on routers with AR9342 chip](https://openwrt.org/tag/ar9342?do=showtag&tag=AR9342)

# Interfaces

TODO
