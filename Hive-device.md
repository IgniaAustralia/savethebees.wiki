Connected Hive includes a hive device that is installed in every hive. The hive device streams data collected from the sensors to the gateway/edge device.

The hive device consists of the following components
* Internal frame with sensors
* External box with sensors and microcontroller with LoRa radio

Sensors are connected as noted [here](https://github.com/IgniaAustralia/savethebees/wiki/sensors)

The microcontroller is an Arduino Uno. It was chosen for its accessibility and community support. There are concerns about its power consumption and it may be replaced in the future with [LoPy](https://pycom.io/product/lopy4/)

[Code for the Hive device can be found here](https://github.com/IgniaAustralia/savethebees/tree/Arbeeno/src/Arbeeno)