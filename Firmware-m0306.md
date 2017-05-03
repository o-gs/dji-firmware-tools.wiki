# Target

The firmware programs application part of STM32F427 micro-controller on the [[Flight Controller board|P3 Flight Controller aka MC]].

# Purpose

The software is responsible of controlling flight - it gathers inputs from IMU, compass, GPS, VPS and other boards, then uses it to provide stable flight by sending instructions to ESC controllers. It also reacts to user input received from Radio controller through OFDM board, or uploaded as series of pre-programmed waypoints. It is responsible of approving the flight - by checking status of ESCs, battery and other modules, and checking internal NFZ information. The flight controller has hundereds of configuration parameters, known as flyc_params.

# Versions

| Marking | Packages | Overview |
| ------- | -------- | -------- |
| 02.01.1543 | P3S_FW_V01.01.0008 P3X_FW_V01.01.0006 P3X_FW_V01.01.0008 | First known version |
| 02.01.1554 | P3S_FW_V01.01.0009 P3X_FW_V01.01.0009 |  |
| 02.01.2305 |  |  |
| 02.02.1544 |  |  |
| 02.02.1555 |  |  |
| 02.02.1568 |  |  |
| 02.02.1570 |  |  |
| 02.03.0010 |  |  |
| 02.03.0013 |  |  |
| 02.04.0005 |  |  |
| 02.04.2565 |  |  |
| 02.04.2567 |  |  |
| 02.04.3328 |  |  |
| 02.04.3589 |  |  |
| 02.04.3845 |  |  |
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
