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

The firmware programs SoC with LTE modem, which handles radio communication (OcuSync) and controls intelligent flight functions (obstacle avoidance). Location of this chip:
- in WM220, LC1860C SoC is on [[WM220 Core Board A]]
- in WM100, LC1860C SoC is on [[WM100 Main Processing Core Board]]
- in WM240, LC1860C SoC is on [[WM240 Core Board]]
- in other products, the location is unknown

This module flips its number between platforms. On WM220 and WM100 it's m0801, while on later platforms, it's m0901. The inconsistency happened because [[m0801|Firmware m0801]] was used for different SoC (custom ASIC) in WM230, and then WM240 included both of these chips - so naming from WM230 was retained.

# Purpose

The module contains programming of a SoC originally designed as main processor in mobile phones; here software-defined part of LTE modem is re-programmed to create OcuSync protocol instead. All stages of the OcuSync transmission are closed within one chip. Remaining processing power and camera interfaces are used to implement obstacle avoidance system (called APAS - Advanced Pilot Assistance System). Specific responsibilities of this chip change between platforms, but its use for OcuSync is constant.

# Versions

TODO

# Structure

The `IM*H` module within FW update package is always encrypted, with AES, using platform-specific `PUEK` (in WM220, WM100) or `UFIE` (in WM240) key.

Decrypted firmware is a JAR file, which when unzipped reveals typical Android boot images (`normal.img`, `recovery.img`), and a 2nd stage bootloader (`bootarea.img`). It also contains new content for system and/or vendor partitions, either as individual files (in WM220) or as [sparse filesystem images](https://forum.xda-developers.com/t/dev-sdat2img-1-1-img2sdat-1-7-o-unpack-re-pack-android-dat-files.2978952/) (in WM240).

The `bootarea.img` has the bootloader encrypted with either `IAEK` key. Like the whole firmware file, it has `IM*H` format, though within the bootloader that part is preceded by a chunk of unencrypted code; the balance of unencrypted-vs-encrypted part changes between platforms - the newer the drone, the less plain code there is.

Boot partitions (`normal.img`, `recovery.img`) have `IM*H` format as well, and are encrypted with the same key as 2nd stage bootloader.

# Boot process

No analysis of the booting procedure were performed.

# OS and Libraries

The firmware is based on Android, though it is cut down and heavily modified version. 2nd stage bootloader is designed to support `IM*H` images, and boot images are supplied in form of such encrypted files. Part of the bootloader is also supplied as `IM*H` image. How much of it is encrypted changes between platforms.

The platform does not support TrustZone, so keys used are directly accessible; though they are not stored in plain form.

User space has the graphical interface part removed, and works like simple Linux distribution. There are several DJI-made native executables and libraries available within the file system. Some of them are running as services, performing designed functions of the module.

# Flashing

TODO

# Interfaces

TODO

