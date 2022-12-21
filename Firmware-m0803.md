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

The firmware is loaded as [bitstream](https://en.wikipedia.org/wiki/Bitstream) into Lattice MachX FPGA,
being stored either in serial flash chip or a SoC which controlls it. Location of the target chip:
- in WM220, LCMXO2 FPGA; is on [[WM220 Core Board A]]
- in WM330, LCMXO3L FPGA; is on [[WM330 Receiver Main Processor 3-in-1 board]]
- in other products, the location is unknown

# Purpose

Used as additional support for collision avoidance and intelligent flight, the FPGA provides a real-time
processing of some related information. Details are not known.

# Versions

TODO

# Structure

The module contains the FPGA [bitstream](https://en.wikipedia.org/wiki/Bitstream) in
[ECP5 format](https://prjtrellis.readthedocs.io/en/latest/architecture/bitstream_format.html)
proprietary to Lattice FPGAs.

The module file start with ECP5 preamable, `0xFFFFBDB3`.

# Boot process

No analysis of the booting procedure were performed.

# OS and Libraries

The module uses [IP core](https://en.wikipedia.org/wiki/Semiconductor_intellectual_property_core)
integrated with [Lattice Synthesis Engine](https://www.latticesemi.com/en/Products/DesignSoftwareAndIP/FPGAandLDS/LatticeDiamond/LatticeSynthesisEngine) synthesis process.

# Flashing

TODO

# Interfaces

TODO
