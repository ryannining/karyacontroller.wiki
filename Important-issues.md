## Important using Repetier Host
To work with this firmware you need to activate Ping-Pong communication on the Repetier Host printer settings.

## EEPROM Settings
After first upload firmware, you need to connect and check the Eeprom configuration for Step/mm and other. Because the firmware doesnot check the Eeprom data and write the default config. you can write all data from the config_pins.h to eeprom by calling gcode M502


## STM32 Eeprom problem
On STM32 every time you upload firmware, the Epprom data is gone, so remember to backup the Eeprom on Repetier Host menu. And import again after upload.

