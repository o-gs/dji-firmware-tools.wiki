### Table of Contents
[Target](#target)  
[Purpose](#purpose)  
[Versions](#versions)  
[Structure](#structure)  
[OS and Libraries](#os-and-libraries)  
[Flashing](#flashing)  
[Interfaces](#interfaces)  

# Target

The module programs the TMS320DM365 firmware. Location of this chip:
- in P3X, it is on [[WM320 Gimbal top board]]
- in OSMO, the location is unknown

# Purpose

Since the camera requires full capabilities of the Ambarella chip for transcoding 4K video, the secondary video encoding channel (for FPV) is processed by a separate hardware. The firmware contains video encoder which prepares video for FPV transmission through Lightbridge. This also allows higher bitrates of FPV transmission than the ones P3S can achieve via shared Ambarella processing.

# Versions

There are multiple versions, encrypted, but not by the usual Dji method.

| Marking | Packages | Timestamp | Overview |
| ------- | -------- | --------- | -------- |
| 00.10.0004 | P3X_FW_V01.01.1003 | 2015-04-30 |  |
| 00.11.0004 | P3X_FW_V01.01.0006 P3X_FW_V01.01.0008 P3X_FW_V01.01.0009 P3X_FW_V01.01.1007 P3X_FW_V01.02.0006 | 2015-05-01 ... 2015-07-10 |  |
| 00.12.0004 | P3X_FW_V01.03.0020 P3X_FW_V01.04.0005 P3X_FW_V01.04.0010 | 2015-07-24 ... 2015-09-02 |  |
| 00.13.0007 | P3X_FW_V01.05.0030 P3X_FW_V01.06.0040 P3X_FW_V01.07.0043_beta P3X_FW_V01.07.0060 P3X_FW_V01.08.0080 P3X_FW_V01.09.0060 P3X_FW_V01.10.0090 | 2015-11-23 ... 2016-11-07 |  |
| 02.14.2330 | OSMO_FW_V01.00.01.19 WM610_FC550_FW_V01.08.00.92 | 2015-10-15 ... 2016-03-24 |  |
| 02.14.2341 | OSMO_FW_V01.04.01.80 | 2015-12-26 |  |
| 02.14.2345 | OSMO_FC550_FW_V01.01.00.02 | 2016-01-19 |  |
| 02.14.2346 | OSMO_FC550R_FW_V01.01.00.01 OSMO_FC550R_FW_V01.01.00.03 OSMO_FC550R_FW_V01.01.00.04 OSMO_FC550R_FW_V01.01.00.10 OSMO_FC550R_FW_V01.02.00.11 OSMO_FC550R_FW_V01.03.00.30 OSMO_FC550R_FW_V01.03.00.40 OSMO_FC550_FW_V01.01.00.03 OSMO_FC550_FW_V01.01.00.04 OSMO_FC550_FW_V01.01.00.05 OSMO_FC550_FW_V01.01.00.07 OSMO_FC550_FW_V01.01.00.08 OSMO_FC550_FW_V01.01.00.09 OSMO_FC550_FW_V01.01.00.11 OSMO_FC550_FW_V01.01.00.13 OSMO_FC550_FW_V01.03.00.30 OSMO_FC550_FW_V01.03.00.40 OSMO_FW_V01.05.01.88 OSMO_FW_V01.05.01.89 OSMO_FW_V01.05.01.92 OSMO_FW_V01.05.01.93 OSMO_FW_V01.05.01.94 OSMO_FW_V01.05.01.95 OSMO_FW_V01.05.01.96 OSMO_FW_V01.05.01.97 OSMO_FW_V01.05.02.00 OSMO_FW_V01.06.02.10 OSMO_FW_V01.08.02.30 OSMO_FW_V01.08.02.35 OSMO_FW_V01.08.02.36 OSMO_FW_V01.08.02.40 WM610_FW_V01.08.00.92 | 2016-01-31 ... 2016-09-26 |  |

# Structure

TODO

# OS and Libraries

TODO

# Flashing

Since this firmware is used on many various products, some of the flashing methods may not be listed here. Some methods may also not apply to a specific platform.

## By official package in camera

The official way of flashing the firmware is by inserting an SD-card with firmware package file into the drone camera. The camera will extract modules from the package and distribute them to proper target components. It requires the firmware in bin form to exist in root directory of the SD-card.

In order for the firmware to be accepted:
- it cannot be compressed on the SD-card
- no newer firmware should exist on the card
- the firmware must have original file name, specific to the product
- the firmware must match the product being updated
- the new firmware needs to be newer than current, or current needs to allow rollback to the target version
- if a proper FW_DEBUG file (ie. P3X_FW_DEBUG for P3X and P3S) exists in the root directory of SD-card, the version checking rules above does not apply

After the upgrade, two logs will be created on the SD-card. The more verbose log will have the hidden attribute set. It is best to check that log for a result information.

## By firmware module in camera

The camera can also upgrade specific modules of the drone if properly named files are found on the SD-card. The firmware module file needs to be unencrypted - flashing an encrypted firmware this way will cause the updated device to crash during startup, and the only way to bring it back to life will be to hook to it directly and flash it using a hardware programmer stick.

For P3X and current firmware lower than P3X_FW_V01.05.0030 the proper file name is "DM368Fw.bin". For newer current firmware version, the accepted file name in P3X is "PDM368Fw3.bin".

After the upgrade, log files will be created on SD-card, similar to the method with package.

## By service serial port

It is also possible to boot the chip into a mode which allows programming it via serial port. Since the board requires 3.3V serial interface, you will need USB to TTL converter (aka FTDI adapter) which supports this voltage.

To switch the boot mode, short the Boot Select service pad to 3.3V. Connect your 3.3V TTL converter to service pads 368_U0_RXP, 368_U0_TXP and GND. Don't worry about connecting RX and TX incorrecly, switching them will not damage anything, it just won't work. Then, use TI utilities on connected PC to flash your new image:
<pre>sfh_DM36x -nandflash -v -p "COM21" ubl1.img u-boot.img</pre>

You will need the unencrypted images of TI DaVinci Linux and the U-boot bootloader to do the flashing.

You can look at the [description of the flashing procedure for Lightbridge](http://www.phantompilots.com/threads/lightbridge-firmware-problem-and-solution-firmware-version-not-found-by-dji-assistant-tool.77073/) for some details.

# Interfaces

TODO
