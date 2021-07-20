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

TODO - verify

DJI Intelligent Flight Battery for Mavic is a 3830mAh, 11.4V LiPo-3s battery, supporting up to 27 minutes of flight time. The battery also has built-in sensors and bright LEDs that let you know the status and remaining power. It contains automatic discharge feature to avoid swelling (fully charged LiPo cells release hydrogen), and Permanent Failure feature which disables the battery in case of damage or unexpected behavior of cells.

The battery management system chip (TI BQ30Z55) is queried for data by a small micro-controller (TI MSP430) through a [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System). That micro-controller sends updates to the FC in regard to current battery status.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| P01690.06 |  |

# Parts

## Version P01690.06 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| CON | 1 | | MSD-DB01F-10P, MISTA 10A pitch 2.5mm 10 pin connector | [description](http://www.mista-connector.com/pd.jsp?id=9) |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| BQ30Z55 |  | Battery control chip; it has firmware, but that is not publicly available. |
| MSP430 |  | Small micro-controller which queries the BQ30Z55 for battery status and sends the information to Flight Controller. |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 10-slab EXT PWR | External connector of the battery; provides power input and output, and serial interface. |

## External connector of the battery

Here is the connector pinout:

| Pin | Function |
| --- | --- |
| 1 | unkn? |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

TODO

# Schematics

No schematics available.
