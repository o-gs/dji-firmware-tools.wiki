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

The WiFi Repeater board contains transceiver which repeats the live feed access point from the drone.
Having the access point repeated near the RC allows reliable access to the wifi regardless of quality
of wifi receiver within the mobile device.

# Variants

Several versions of the board are known.

| Marking               | Overview |
| --------------------- | ---------------------- |
| WM301_REPEATER_2G_V1 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| Atheros AR9342 | 1 |  | AR9003 family, Highly-Integrated and Feature-Rich IEEE 802.11n 2x2 2.4/5 GHz Premium SoC for Advanced WLAN Platforms | [similar datasheet](https://www.alldatasheet.com/datasheet-pdf/pdf/1132434/ETC2/AR9344.html) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| AR9342 | similar to [[m0700\|Firmware m0700]] | Repeats Wi-fi access point with live feed from the drone.  |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| UART_RX  | UART console of AR9342, receive line |
| UART_TX  | UART console of AR9342, transmit line |
| GND  | Ground |

# Board view

Top of a WM301_REPEATER_2G_V1 board:

[![WM301 Wifi Repeater board v1 A top](P330-photos/WM301-Wifi-Repeater-boardv1a-top-mq.jpg)](P330-photos/WM301-Wifi-Repeater-boardv1a-top.png)

Bottom of the WM301_REPEATER_2G_V1 board:

[![WM301 Wifi Repeater board v1 A bottom](P330-photos/WM301-Wifi-Repeater-boardv1a-btm-mq.jpg)](P330-photos/WM301-Wifi-Repeater-boardv1a-btm.png)

# Schematics

No schematics available.
