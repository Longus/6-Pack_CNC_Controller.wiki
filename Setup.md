## Install the Firmware

Do this before installing the ESP32 Dev Module in the 6-Pack CNC Controller.

  - See the [Grbl_Esp32 firmware wiki](https://github.com/bdring/Grbl_Esp32/wiki)
  - See the [FluidNC firmware wiki](https://github.com/bdring/FluidNC/wiki)
    - Newbie Guide to [Set Up FluidNC Using macOS](https://github.com/Longus/FluidNC/wiki/Set-Up-FluidNC-Using-macOS)

## Be Careful and Check Your Work

The 6 Pack is designed to be robust in operation, but you need to be careful when assembling it. A few thing can cause irreparable damage.
- Disconnect the Power Supply, and any USB connection to the ESP32
- **Do not install a module while power is on**, either main power, or the ESP32 is connected via USB

## Install the Modules

1. Install the ESP32 Dev Module
  - The USB end goes on the board edge side
  - There are extra connectors to deal with different width modules
<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/08/esp32attach.png" width="500">

  - Ensure the module is **not backwards or offset** by one pin (this will likely break the ESP32 and possibly damage other items)

2. Install the Stepper Driver Modules

  - The 6-Pack has a few pins labeled, match those labels to the labels on the modules when installing
  - Ensure the module is **not backwards or offset** by one pin (this causes the high current and high voltage of the input power supply to be routed to places that cannot handle it, which will probably break just about everything)
  - Install the heat sinks

3. Install the CNC I/O Modules

  - Ensure the module is **not offset** by one pin (this will likely break the module and could damage the esp32)
  - Secure each module with (1) M3x8 self threading screw from the top using a 2.5mm Allen wrench

4. Hook Up the Main Power
  - Disconnect the Power Supply from the mains electricity
  - Connect the Power Supply to the 6-Pack CNC Controller ensuring the main **power is not backwards** (this will break just about everything)

## Pre Power-On Check List

- Program the ESP32 for the first time while it is not installed in the 6-Pack CNC Controller
- Verify the startup messages via a [USB serial](https://github.com/Longus/Grbl_Esp32/wiki/Serial-Port-Setup-and-Usage) connection.  
- After assembling or changing modules, give one last check for orientation and alignment.  
- Are all module in the correct sockets?
- Are they oriented properly?
- Is the there any offset on the pins?
- Are they screwed down?
- Are all the jumpers set properly?
- Is the ESP32 installed and oriented properly?
- Is the main power within the voltage spec?
- Are the +/- wires in the right orientation?
- Apply main power first
- Install USB (if you are using it) second

## Adjust the Voltage Ouput

This [video](https://www.youtube.com/watch?v=89BHS9hfSUk) gives an excellent guide for the DRV8825.