# WiiArePortable

A custom power board for a trimmed Wii. Contains U10 emulation and a STM32 for a OLED screen.

![Board](/3d/render/transparent.png)

# Logic

This board uses a STM32 as the whole "brain". The microcontroller allows you to see the current battery level without turning on the Wii. When the power button is pressed, only the oled turns on, displaying the current battery level and a prompt to turn on the Wii. when the power button is pressed another time, the mcu starts the power regulators, turning on the Wii

# Board

The board is sectioned into 3 sections:

## Audio

The audio coming from the Wii is amplified for the integrated speaker, and for volume control, a digital pontiometer so the sound isn't too loud for headphones (the headphones don't get amplified)

![Audio part of the schematic](/Assets/Audio_sketch.png)

## Logic

This board uses a STM32 as the whole "brain". The microcontroller allows you to see the current battery level without turning on the Wii. When the power button is pressed, only the oled turns on, displaying the current battery level and a prompt to turn on the Wii. when the power button is pressed another time, the mcu starts the power regulators, turning on the Wii

![MCU schematic](/Assets/Mcu_sketch.png)

This part also contains the usb-c connector used for charging the device.

## Power

The power is pretty standard. A couple of buck converters that regulate the 9V of the 2 batteries and sends them straight to the pads to be connected to the trimmed wii.

![Power schematic](/Assets/Power_sketch.png)
![Charge schematic](/Assets/Pwr_sketch.png)

# PCB

The board is made to be functional. It's a 4 layer board and it uses 4 screws for mounting.

![render](/3d/render/1.png)

# Credits

[Phantom](https://phantom.hackclub.com) (a Hackclub program)

[Kicad](https://kicad.org) - used for designing the board

[Blender](https://blender.org) - renders