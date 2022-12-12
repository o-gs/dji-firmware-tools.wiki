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

The GPS module receives messages from [GNSS satellites](https://en.wikipedia.org/wiki/GNSS) and provides the Flight Controller with current global coordinates.

The GPS [Patch Antenna](https://en.wikipedia.org/wiki/Patch_antenna) usually has factory cut-ins to improve impedance match. One corner of the antenna is also cut, to widen bandwidth. The antenna is excited through a coaxial line, from other side of the board.
# Variants

There are multiple versions of the board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01559.08 |  |

# Parts

## Version P01559.08 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| INPAQ G244 | 1 |  | Ceramic patch antenna for GNSS band |  |

# Programming

The u-blox modules are programmable, but there is no capability of updating GPS firmware via WM220 firmware package.

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| todo | n/a |  |

# External interfaces

Connector on the board is:

| Marking               | Overview |
| --------------------- | ---------------------- |
| Tied 6 Wires | Supplies power and allows I/O with the board |

## Tied 6 Wires connector

Here is the connector pinout:

| Pin | Label  | Function |
| --- | ------ | -------- |
| 1   | SDA    | I2C data line |
| 2   | SCL    | I2C clock line |
| 3   | TX     | UART Transmit |
| 4   | RX     | UART Receive |
| 5   | GND    | Ground |
| 6   | +5V    | Power to GPS board |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a P01559.08 board, antenna visible:

[![GPS Module board v8 top](WM220-photos/WM220-GPS-Module-boardv8a-top-mq.jpg)](WM220-photos/WM220-GPS-Module-boardv8a-top.png)

Bottom of the P01559.08 board, SMD components visible:

[![GPS Module board v8 bottom](WM220-photos/WM220-GPS-Module-boardv8a-btm-mq.jpg)](WM220-photos/WM220-GPS-Module-boardv8a-btm.png)

# Schematics

No schematics available.
