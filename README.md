# WiiArePortable

A custom power board for a trimmed wii. Contains U10 emulation and a STM32 for a OLED screen.

# Logic

This board uses a STM32 as the whole "brain". The microcontroller allows you to see the current battery level without turning on the Wii. When the power button is pressed, only the oled turns on, displaying the current battery level and a prompt to turn on the Wii. when the power button is pressed another time, the mcu starts the power regulators, turning on the Wii

# Board

The board is sectioned into 3 sections:

## Audio

!(Audio part of the skematic)[/Assets/Audio_sketch.png]