To compile and upload using ESP8266 boards, please read how to add esp8266 to arduino [here](https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide/installing-the-esp8266-arduino-addon) 

- To enable wifi, add library WebSocketServer by  Markus sattler
- To enable telegrambot, add library Telegrambot by  Casa Jasmina


Compiling on ESP board is taking long time on first compile, and every time you change settings, like com port for upload, speed, it will clean the build and take long time to compile again.

Wemos D1 doesnot have enough pin to operate 3D printer 4 axis. so i trick it by using same pin for Z direction and Edirection. This can cause problem if the E and Z move together continuously.

If just move rarely, i think we can ignore the problem, because it will move the Z and move E later.

This problem causing the Vase mode in Cura does'not work. There is nothing cure for now 

Also, because we don't use Enable pin, the Enable function must be provided using hardware Switch. First it feel weird, but after many time use it, i think its nor problem at all.

