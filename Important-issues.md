## Important using Repetier Host
To work with this firmware you need to activate Ping-Pong communication on the Repetier Host printer settings.
![image](https://user-images.githubusercontent.com/11457832/41921400-f9f6ff6a-798c-11e8-992a-fa64b96dc9c5.png)

## EEPROM Settings
After first upload firmware, you need to connect and check the Eeprom configuration for Step/mm and other. Because the firmware doesnot check the Eeprom data and write the default config. you can write all data from the config_pins.h to eeprom by calling gcode M502

![image](https://user-images.githubusercontent.com/11457832/41921457-1db27e98-798d-11e8-95fc-ade46137d694.png)


## STM32 Eeprom problem
On STM32 every time you upload firmware, the Epprom data is gone, so remember to backup the Eeprom on Repetier Host menu. And import again after upload.

