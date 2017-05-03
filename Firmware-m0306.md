# Target

The firmware programs STM32F427 micro-controller on the [[Flight Controller board|P3 Flight Controller aka MC]].

# Purpose

The software is responsible of controlling flight - it gathers inputs from IMU, compass, GPS, VPS and other boards, then uses it to provide stable flight by sending instructions to ESC controllers. It also reacts to user input received from Radio controller through OFDM board, or uploaded as series of pre-programmed waypoints. It is also responsible of approving the flight - by checking status of ESCs, battery and other modules, and checking internal NFZ information. The flight controller has hundereds of configuration parameters, known as flyc_params.

# Versions

TODO

# Structure

TODO

# Libraries

TODO

# Flashing

TODO

# Interfaces

TODO
