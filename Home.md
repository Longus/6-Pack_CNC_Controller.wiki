# Welcome to the 6-Pack_CNC_Controller wiki!

<img src="https://user-images.githubusercontent.com/189677/93836185-74c27500-fc47-11ea-8bed-5d419974c196.jpg" width="600">

## Basic Setup
Follow the order shown in the sidebar, under 6-Pack Setup.
  

## Choosing Components

### Software

#### Grbl_Esp32 firmware [wiki](https://github.com/bdring/Grbl_Esp32/wiki)

Example Machine Definitions [here](https://github.com/Longus/6-Pack_CNC_Controller/blob/master/machine_defs/) are for reference only. They are not actively maintained, so they may not compile in future versions of Grbl_ESP32.

Machine definitions in the main Grbl_ESP32 repo are maintained and can be used as a reference to fix problems:

  - [6_pack_Lowrider_stepstick_v1.h](https://github.com/bdring/Grbl_Esp32/blob/main/Grbl_Esp32/src/Machines/6_pack_Lowrider_stepstick_v1.h)
  - [6_pack_external_XYZ.h](https://github.com/bdring/Grbl_Esp32/blob/main/Grbl_Esp32/src/Machines/6_pack_external_XYZ.h)
  - [6_pack_TMC2130_XYZ_Test.h](https://github.com/bdring/Grbl_Esp32/blob/main/Grbl_Esp32/src/Machines/6_pack_TMC2130_XYZ_Test.h)
  - [6_pack_MPCNC_stepstick_v1.h](https://github.com/bdring/Grbl_Esp32/blob/main/Grbl_Esp32/src/Machines/6_pack_MPCNC_stepstick_v1.h)

You can also ask for help on Slack{✪is this still current, what's the link?} [Discord](https://discord.gg/gfqXM8wueB).

#### FluidNC firmware [wiki](https://github.com/bdring/FluidNC/wiki)

This firmware for the ESP32 is a leap forward from Grbl_Esp32, and is currently under intensive development.

### Power Supply

The recommended voltage is 12VDC - 36VDC (40VDC Max) for version 1.5 and later and 12VDC - 24VDC (28VDC Max) for earlier versions. Current should be rated for whatever your stepper drivers will need plus about 1A extra for the rest of the electronics.

### ESP32 Dev Kit

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/04/esp32_1.png" width="250">

The 6-Pack CNC Controller uses a plug in ESP32 Dev Kit Module. There is some great information about the module types used with Grbl_ESP32 [here](https://github.com/Longus/Grbl_Esp32/wiki/ESP32-DevKit-Versions#which-devkit). The bottom line is you need a 38 pin, 2 x 19 module with male pins on the bottom side. Row spacing can be 1.0" 1.1" or 1.2". The ESP32 CPU in the module should be the dual core ESP32-WROOM-32D. Espressif calls this Dev Kit module the [ESP32-DevKitC-32D](https://www.mouser.com/ProductDetail/Espressif-Systems/ESP32-DevKitC-32D/?qs=%2Fha2pyFadugghcwsr%252BfCfoiPKVRrwUbD0eThxd%2FUYFY7U8Wh9XQ4LHYEl5esmHGZ)

**Note:** If your enclosure can deal with an external antenna, get that one{✪name?}. The Wifi performance will be significantly better. Here they are at [Mouser](https://www.mouser.com/ProductDetail/Espressif-Systems/ESP32-DevKitC-32U?qs=%252BEew9%252B0nqrCEVvpkdH%2FG5Q%3D%3D)

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/12/esp32_ant2.png" width="250">

### Stepper Motor Drivers

Full rated current for these drivers cannot be used, unless cooling with a fan and module heatsinks are utilized.

* [Standard Stepper Motor Plugin Drivers](https://github.com/Longus/6-Pack_CNC_Controller/wiki/Standard-StepStick-Driver-Modules)
* [Trinamic SPI Stepper Drivers](https://github.com/Longus/6-Pack_CNC_Controller/wiki/Trinamic-SPI-Driver)
* [External Drivers](https://github.com/Longus/6-Pack_CNC_Controller/wiki/Using-External-Stepper-Drivers)
* UART type motors like TMC2209 are not supported yet. The TMC2209 can be used in StepStick mode, called SilentStepStick. The UART is not used, so you are forced into 16x microstepping and SpreadCycle (not silent) mode. Set jumper like StepStick drivers. 


### CNC I/O Modules

* Design
  * [Design Spec](https://github.com/Longus/6-Pack_CNC_Controller/wiki/CNC-Module-Definition)
  * [I/O Pin Map for all 6 Pack Sockets](https://github.com/Longus/6-Pack_CNC_Controller/wiki/Socket-Pin-Number-Mapping)
* Existing Modules
  * [List of Existing CNC I/O Modules](https://github.com/Longus/6-Pack_CNC_Controller/wiki/CNC-I-O-Module-List)



