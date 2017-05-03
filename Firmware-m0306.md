# Target

The firmware programs application part of STM32F427 micro-controller on the [[Flight Controller board|P3 Flight Controller aka MC]].

# Purpose

The software is responsible of controlling flight - it gathers inputs from IMU, compass, GPS, VPS and other boards, then uses it to provide stable flight by sending instructions to ESC controllers. It also reacts to user input received from Radio controller through OFDM board, or uploaded as series of pre-programmed waypoints. It is responsible of approving the flight - by checking status of ESCs, battery and other modules, and checking internal NFZ information. The flight controller has hundereds of configuration parameters, known as flyc_params.

# Versions

There are two separate firmware version lines for different products, both running on the same hardware.

| Marking | Packages | Overview |
| ------- | -------- | -------- |
| 02.01.1543 | P3S_FW_V01.01.0008 P3X_FW_V01.01.0006 P3X_FW_V01.01.0008 | First known version |
| 02.01.1554 | P3S_FW_V01.01.0009 P3X_FW_V01.01.0009 |  |
| 02.01.2305 | P3X_FW_V01.01.1003 |  |
| 02.02.1544 | P3S_FW_V01.02.0007 P3S_FW_V01.02.0008 P3X_FW_V01.02.0006 |  |
| 02.02.1555 | P3S_FW_V01.03.0020 P3X_FW_V01.01.1007 P3X_FW_V01.03.0020 |  |
| 02.02.1568 | P3C_FW_V01.00.0014_Beta |  |
| 02.02.1570 | P3C_FW_V01.00.0017_Beta P3C_FW_V01.00.0020 |  |
| 02.03.0010 | P3X_FW_V01.04.0005 |  |
| 02.03.0013 | P3C_FW_V01.01.0030 P3S_FW_V01.04.0010 P3X_FW_V01.04.0010 |  |
| 02.04.0005 | P3C_FW_V01.02.0040 P3S_FW_V01.05.0030 P3X_FW_V01.05.0030 |  |
| 02.04.2565 | P3XW_FW_V01.01.0000 |  |
| 02.04.2567 | P3C_FW_V01.03.0050 P3C_FW_V01.04.0050 P3S_FW_V01.06.0040 P3XW_FW_V01.02.0010 P3XW_FW_V01.03.0010 P3X_FW_V01.06.0040 WM610_FC550_FW_V01.08.00.92 WM610_FW_V01.08.00.92 |  |
| 02.04.3328 | P3C_FW_V01.04.0060 P3C_FW_V01.04.0060 P3S_FW_V01.07.0060 P3XW_FW_V01.03.0020 P3X_FW_V01.07.0060 |  |
| 02.04.3589 | P3C_FW_V01.05.0070 P3S_FW_V01.08.0080 P3XW_FW_V01.04.0030 P3X_FW_V01.08.0080 |  |
| 02.04.3845 | P3C_FW_V01.05.0074 P3C_FW_V01.06.0083 P3C_FW_V01.06.0086 P3C_FW_V01.07.0082 P3C_FW_V01.07.0084 P3C_FW_V01.07.0090 P3XW_FW_V01.04.0036 P3XW_FW_V01.05.0040 |  |
| 02.04.5127 |  |  |
| 02.04.5136 |  |  |
| 02.04.5138 |  |  |
| 02.04.5143 |  |  |
| 02.04.5148 |  |  |
| 03.01.1317 |  |  |
| 03.01.1342 |  |  |
| 03.01.1348 |  |  |
| 03.01.1639 |  |  |
| 03.01.1723 |  |  |
| 03.01.3915 |  |  |
| 03.01.3915 |  |  |
| 03.01.3940 |  |  |
| 03.01.3943 |  |  |
| 03.01.5123 |  |  |
| 03.01.5163 |  |  |
| 03.01.5165 |  |  |
| 03.01.5166 |  |  |
| 03.01.5243 |  |  |
| 03.02.2626 |  |  |
| 03.02.2652 |  |  |
| 03.02.2655 |  |  |
| 03.02.2814 |  |  |
| 03.02.2854 |  |  |
| 03.02.2859 |  |  |
| 03.02.2863 |  |  |
| 03.02.2867 |  |  |
| 03.02.2871 |  |  |
| 03.02.2880 |  |  |
| 03.02.2886 |  |  |
| 03.02.3070 |  |  |
| 03.02.3071 |  |  |
| 03.02.3326 |  |  |
| 03.02.3609 |  |  |
| 03.02.3616 |  |  |
| 03.02.3838 |  |  |
| 03.02.4094 |  |  |
| 10.00.0000 | A3_FW_V02.00.00.01 | Version marking doesn't look right |
| 105.43.48898 | AI900_AGR_FW_V01.00.00.29 | Version marking doesn't look right |

# Structure

TODO

# Libraries

TODO

# Flashing

TODO

# Interfaces

TODO
