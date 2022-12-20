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

The Air Side Video Encoder board does real-time digital video stream compression for radio transfer. That stream can then be decoded and viewed on Ground Side.

# Variants

Several versions of the board are known. Additinally, the board is very similar to [[IG800 Video Encoder board]].

| Marking               | Overview |
| --------------------- | ---------------------- |
| P00924.04 |  |
| P00924.05 |  |

# Parts

| Marking               | Amt. | Pkg. | Function | Specification |
| --------------------- | ----:| ---- | -------- | ------------- |
| TI DaVinci DM365AAAROI 48PDCN0 61 644A AAR | 1 |  | Media Processor |  |
| 5DK77 D9PSK P6L7 | 2 |  | Micron 2Gbit DDR3 SDRAM | [description](https://www.micron.com/products/dram/ddr3-sdram/part-catalog/mt41k128m16jt-125-it) |
| 2JE12 NW362 6TTH | 1 |  | Micron MT29F?G? NAND |  |
| ADV7650 66CZ-P #1507 3032805.1 CHINA | 1 |  | Analog Devices HDMI decoder chip |  |
| 51511 TI 5316? AJNT | 1 | QFN-8888 | Texas Instruments TVP5151 Ultralow-Power NTSC/PAL/SECAM Video Decoder; 9-Bit Analog-to-Digital Converter | [description](https://www.ti.com/product/TVP5151) |
| PA 5TD/6LB | 2 | 3x3 UDFN/WSON | Mini Linear Regultor; part used is DI&nbsp;AP7361ADJ, but it could also be TI&nbsp;TPS7A16 | [DI&nbsp;datasheet](https://www.diodes.com/assets/Datasheets/AP7361.pdf) [TI&nbsp;description](http://www.ti.com/product/TPS7A16) |
| C ?? ?? | 1 |  | Atmel AT88/ATSHA204 |  |
| A??? | 6 | 8-pin SOT23 | Buck converter |  |

# Programming

| Chips | Firmware | Description |
| --------------------- | ---------------------- | --------------- |
| DM3xx, IS43DR?, MX30LF1G/MT29F1G? | [[m0800\|Firmware m0800]] | Live feed video encoding. |

# External interfaces

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO |  |

# Service interfaces

The following service pads exist on this board:

| Marking               | Overview |
| --------------------- | ---------------------- |
| TODO  |  |

# Board view

Top of a P00924.04 board:

[![IG810 Video Encoder board v4 A top](LB-photos/IG810-Video-Encoder-boardv4a-top-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv4a-top.png)

Bottom of the P00924.04 board:

[![IG810 Video Encoder board v4 A bottom](LB-photos/IG810-Video-Encoder-boardv4a-btm-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv4a-btm.png)

Top of a P00924.05 board:

[![IG810 Video Encoder board v5 A top](LB-photos/IG810-Video-Encoder-boardv5a-top-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv5a-top.png)

Bottom of the P00924.05 board:

[![IG810 Video Encoder board v5 A bottom](LB-photos/IG810-Video-Encoder-boardv5a-btm-mq.jpg)](LB-photos/IG810-Video-Encoder-boardv5a-btm.png)

# Schematics

## Functional diagram

```mermaid
flowchart LR
    DBus-cable((DBus/FC<br/>cable))
    Gimbal-cable((Gimbal<br/>cable))
    HDMI-cable((HDMI<br/>cable))
    AV-cable((AV<br/>cable))
    HDMI-cable===HDMI-Decoder
    Gimbal-cable-- DUML<br/>over CAN<br/>L/H lines ---Gimbal-CAN-trx
    DBus-cable----CAN-Hub
    AV-cable== analog<br/>A/V ===AV-Decoder
    Gimbal-cable== video stream<br/>over USB<br/>G-/G+ lines ====DaVinci-SoC
    subgraph Video Encoder board
    HDMI-Decoder[HDMI<br/>video<br/>decoder]
    AV-Decoder[video<br/>analog<br/>to digital<br/>converter]
    Gimbal-CAN-trx[CAN<br/>tx/rx]
    OFDM-CAN-trx[CAN<br/>tx/rx]
    DBus-CAN-trx[CAN<br/>tx/rx]
    Gimbal-CryptoAuth[ATSHA204<br/>Crypto<br/>Auth]
    DaVinci-SoC[DM365 SoC<br/>video feed<br/>encoder]
    DaVinci-SoC---DaVinci-Xlat(quartz<br/>oscillator)
    DaVinci-SoC---DaVinci-RAM[DDR3<br/>SDRAM<br/>512MB]
    DaVinci-SoC---DaVinci-FLASH[NAND<br/>Flash]
    CAN-Hub[hub?<br/>DM365 UARTs?<br/>uncertain]
    HDMI-Decoder===DaVinci-SoC
    HDMI-Decoder---HDMI-Xlat(quartz<br/>oscillator)
    AV-Decoder===DaVinci-SoC
    AV-Decoder---AV-Xlat(quartz<br/>oscillator)
    Gimbal-CryptoAuth---DaVinci-SoC
    Gimbal-CAN-trx---CAN-Hub
    DBus-CAN-trx---CAN-Hub
    CAN-Hub---OFDM-CAN-trx
    end
    Interboard-OFDM((inter-<br/>board conn<br/>to OFDM))
    OFDM-CAN-trx-- CAN<br/>DUML ---Interboard-OFDM
    DaVinci-SoC== encoded<br/>video stream<br/>over USB ====Interboard-OFDM
```

Thick lines present propagation of video data. The live video feed can be acquired from HDMI, analog A/V,
or wrapped with USB packets from gimbal cable. The DM365 receives the video and converts into compressed
stream with bitrate suitable for radio transmission. Video is wrapped with USB packets again, and sent to
[[Air OFDM Transceiver board|IG810 Air OFDM Transceiver board]].

Telemetry and C&C packets in DUML format are exchanged through two sources - from FC, and from Gimbal.
Both are provided to the [[Air OFDM Transceiver board|IG810 Air OFDM Transceiver board]], also over CAN.

## Hardware schematics

No schematics available.
