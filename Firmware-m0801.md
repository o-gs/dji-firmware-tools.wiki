### Table of Contents
[Target](#target)  
[Purpose](#purpose)  
[Versions](#versions)  
[Structure](#structure)  
[OS and Libraries](#os-and-libraries)  
[Flashing](#flashing)  
[Interfaces](#interfaces)  

# Target

The firmware programs SoC which handles video encoding and flight control. Location of this chip:
- in WM230, H3 Eagle SoC is on [[WM230 Main Core Processor board]]
- in WM240, H3 Eagle SoC is on [[WM240 Core Board]]
- in other products, the location is unknown

Note that within WM220 and WM100, the m0801 module identifier is used to store something different - there's [[m0901|Firmware m0901]] instead. So the information on this page does not apply to these platforms.

# Purpose

The module contains programming of a SoC which handles image sensor and video encoding, but also flight control. Additionally, it uses TrustZone to (semi)securely store cryptographic keys, and is the component which controls firmware update process of the drone.

# Versions

TODO

# Structure

The `IM*H` module within FW update package is always encrypted, with AES, using platform-specific `UFIE` key.

Decrypted firmware is a JAR file, which when unzipped reveals typical Android boot images (`normal.img`, `recovery.img`), and a 2nd stage bootloader (`bootarea.img`). It also contains new content for system and vendor partitions, as [sparse filesystem images](https://forum.xda-developers.com/t/dev-sdat2img-1-1-img2sdat-1-7-o-unpack-re-pack-android-dat-files.2978952/) (`*.new.dat`, `*.transfer.list`).

The `bootarea.img` has the bootloader encrypted with `TBIE` key. Like the whole firmware file, it has `IM*H` format, though within the bootloader that part is preceded by a little chunk of unencrypted data, usually public part of `PRAK` RSA key.

Boot partitions (`normal.img`, `recovery.img`) are encrypted with `TBIE` key, and have `IM*H` format as well.

### Keys derivation

Encryption keys, like in all DJI products, are identified by four-byte character code, comprising of English letters. Production keys have the letters in upper case. Most of the keys is derived within TrustZone, using CryptoCell algorithms, from several input character arrays, including: master key, public part of `PRAK` RSA key, and a string containing short description of the key. Not all of the information required to derive a key is included in the `TZOS` binary available within boot partitions.

# OS and Libraries

Since WM230, the software is divided into normal part and trusted part. Normal part runs directly on the ARM CPU, while trusted part is executed within hardware-accelerated [ARM TrustZone](https://developer.arm.com/ip-products/security-ip/trustzone).

### Normal part

The firmware is based on Android, though it is cut down and heavily modified version. Internal 1st stage bootloader is designed to support `IM*H` images, and boot images are supplied in form of such encrypted files. The 2nd stage bootloader is also supplied as `IM*H` image, preceded by public RSA key used to sign its header. Note that 1st stage bootloader is not loaded from eMMC - it is within internal ROM of the chip.

User space has the graphical interface part removed, and works like simple Linux distribution. There are several DJI-made native executables and libraries available within the file system. Some of them are running as services, performing designed functions of the module. Some tools, like `dji_fw_verify` (used to verify and decrypt firmware updates), are relaying encryption-related operations to TrustZone.

### Trusted part

This part is based on [OP-TEE OS](https://optee.readthedocs.io/en/latest/general/about.html) which is stored within boot images (`normal.img`, `recovery.img`).

Encryption algorithms are hardware-accelerated using [CryptoCell 310 SDK library](https://infocenter.nordicsemi.com/topic/com.nordic.infocenter.sdk5.v12.2.0/lib_cryptocell.html) provided by Nordic Semiconductor.

The Normal part sends commands to Trusted Part using Secure Monitor Calls. Besides generic SMC commands from OP-TEE, the DJI firmware also defines few custom commands.

[Trusted Applications](https://optee.readthedocs.io/en/latest/architecture/trusted_applications.html) running within the TrustZone are in standard TA format, but wrapped with `IM*H` header and encrypted. The application loading function decrypts the TA file automatically before execution.

# Flashing

TODO

# Interfaces

TODO

