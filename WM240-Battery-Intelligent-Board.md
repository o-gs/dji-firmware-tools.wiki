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

DJI Intelligent Flight Battery for Mavic 2 is a 3850mAh, 15.4V LiPo-4s battery, supporting up to 31 minutes of flight time. The battery also has built-in sensors and LEDs which let you know the status and remaining power. It contains automatic discharge feature to avoid swelling (fully charged LiPo cells release hydrogen), and Permanent Failure feature which disables the battery in case of damage or unexpected behavior of cells.

The battery management system chip (TI BQ9003) communicates with FC directly, through [Smart Battery System protocol](https://en.wikipedia.org/wiki/Smart_Battery_System), with some small modifications introduced by DJI.

The SBS protocol defines battery-related commands to be transferred over [SMBus](https://en.wikipedia.org/wiki/System_Management_Bus), which in turn is deviced from [I2C](https://en.wikipedia.org/wiki/I%C2%B2C).

# Variants

There are multiple versions of the board.

| Marking               | Overview |
| --------------------- | ---------------------- |
| PP000062.05 |  |

# Parts

## Version PP000062.05 components

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| BQ9003 | 1 | TSSOP-30 | Li-Ion Battery Pack Manager; the specific chip was only made available by TI for a few customers, but it is relatively similar to BQ40Z50. The DJI-modified firmware presents the chip as BQ40z307. |  |
| 1C530l Prm 1829 C2 481000 | 4 | | Nexperia N-channel 30V 1.55mOhm logic level MOSFET in LFPAK using NextPower technology | [description](https://www.nexperia.com/products/mosfets/power-mosfets/PSMN1R5-30YLC.html) |
| 102 | 1 | | SMD Resistors |  |
| 2m0 | 2 | | SMD Resistors |  |
| CD | 1 | |  |  |
| 10-slab EXT PWR CON | 1 | | MSD-DB05F-10P, MISTA pitch 2.5mm 10 slab connector | [description](http://www.mista-connector.com/pd.jsp?id=8) |
| 5-pin BAL CON | 1 | | Molex 53261-7005 PicoBlade pitch 1.25mm 5 pin connector | [description](https://www.molex.com/molex/products/part-detail/pcb_headers/0532617005) |
| 8-pin IFC FFC CON | 1 | | FFC pitch 0.5mm 8 pin connector |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| BQ9003 | [[m1100\|Firmware m1100]] | Battery Management System chip firmware. |

# External interfaces

Connectors on the board are:

| Marking               | Overview |
| --------------------- | ---------------------- |
| 10-slab EXT PWR CON | External connector of the battery; provides power input and output, and serial interface. |
| 5-pin BAL CON | Cells balancing connector. |
| 8-pin IFC FFC CON | Interface connector, for charge level LEDs and power button. |

## External connector of the battery

Here is the connector pinout:

| Pin | Label   | Function |
| --- | ------- | -------- |
| 1   | PACK+   | +15.4V from battery cells |
| 2   | PACK+   |  |
| 3   | PACK+   |  |
| 4   | PACK+   |  |
| 5   | SDA     | SMBus data line |
| 6   | SCL     | SMBus clock line |
| 7   | GND     | Ground for both the PACK+ and the SMBus |
| 8   | GND     |  |
| 9   | GND     |  |
| 10  | GND     |  |

## Cells balancing connector

Here is the connector pinout:

| Pin | Label  | Function |
| --- | ------ | -------- |
| 1   | GND    |  |
| 2   | CELL1  |  |
| 3   | CELL2  |  |
| 4   | CELL3  |  |
| 5   | CELL4  |  |

## Interface connector

Here is the connector pinout:

| Pin | Label  | Function |
| --- | ------ | --- |
| 1   | GND    | Ground |
| 2   | B_I    | Safety Switch In |
| 3   | B_O    | Safety Switch Out |
| 4   | RL_0   | LED ctrl 0 |
| 5   | RL_1   | LED ctrl 1 |
| 6   | RL_2   | LED ctrl 2 |
| 7   | KEY    | Main Power button (pulled high by default) |
| 8   | GND    | Ground |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Board view

Top of a PP000062.05 board:

[![WM240 Battery Intelligent board v6 top](WM240-photos/WM240-Battery-Intellig-boardv5a-top-mq.jpg)](WM240-photos/WM240-Battery-Intellig-boardv5a-top.png)

Bottom of the PP000062.05 board:

[![WM240 Battery Intelligent board v6 bottom](WM240-photos/WM240-Battery-Intellig-boardv5a-btm-mq.jpg)](WM240-photos/WM240-Battery-Intellig-boardv5a-btm.png)

# Schematics

## Functional diagram

```mermaid
flowchart LR
    Connector-BAT((batt<br/>connec<br/>tor))
    subgraph Battery Intelligent board
    direction LR
    BatteryBMS[BQ9003 BMS<br/>Li-Ion pack<br/>manager]
    BattFeedbackR(0.01 Ohm<br/>feedback<br/>resistor)
    EnablePackFET(MOSFET<br/>output<br/>control)
    EnableChargeFET(MOSFET<br/>charge<br/>enable)
    EnableDischargeFET(MOSFET<br/>internal<br/>discharge<br/>enable)
    DischargeR(discharge<br/>resistor)
    DischargeR---EnableDischargeFET
    BatteryBMS-- DSG ---EnableDischargeFET
    BatteryBMS-- PCHG ---EnablePackFET
    BatteryBMS-- CHG ---EnableChargeFET
    end
    subgraph Batt.Iface brd
    BatteryButton(button)
    BatteryLEDs(LEDs)
    end
    BatteryButton---BatteryBMS
    BatteryLEDs---BatteryBMS
    subgraph Li-Po cells pack
    direction TB
    BatteryCell1(battery<br/>cell 1)
    BatteryCell2(battery<br/>cell 2)
    BatteryCell3(battery<br/>cell 3)
    BatteryTempSense(NTC<br/>thermistor)
    BatteryCell1===BatteryCell2
    BatteryCell3===BatteryCell2
    end
    BattFeedbackR===BatteryCell1
    BatteryBMS-- VSS ---BatteryCell1
    BatteryBMS---BatteryCell2
    BatteryBMS---BatteryCell3
    Connector-BAT== PACK- ===BattFeedbackR
    BatteryBMS-- SRn ---BattFeedbackR
    BatteryBMS-- TS ---BatteryTempSense
    EnableDischargeFET===BatteryCell3
    EnablePackFET===EnableDischargeFET
    EnableChargeFET===EnableDischargeFET
    Connector-BAT== PACK+ ===EnablePackFET
    Connector-BAT== PACK+ ===EnableChargeFET
    Connector-BAT-- SMBus ---BatteryBMS
```

Thick lines are the ones transferring high power. Feedback resistor for measuring current is
inserted into negative line, while all the MOSFET switches are within positive line. The three
Li-Po cells are connected in series, so that the voltage sums up.

The Battery Management System chip supports status LEDs and a button, which are placed on
separate interface board. The output connector includes SMBus lines, which allow to exchange
packets described in Smart Battery Specification, as well as some DJI-specific extensions.

The charge level, as well as errors and faults detected within the BMS, can be shown on four
LEDs. Specifics of how the interface and the buttons work, as well as extensions to the SBS
protocol, require implementation within the BMS firmware. Therefore, the firmware is not a
stock TI version, but a modification of TIs firmware code by DJI engineers.

## Hardware schematics

No schematics available.
