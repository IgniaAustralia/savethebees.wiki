Connected Hive includes several sensors that measure conditions inside the hive and near the hive. The sensors stream these measurements to the [hive device](https://github.com/IgniaAustralia/savethebees/wiki/hive-device). Sensors are mounting on both the internal and external components of the hive device.

We need provide data from both the farmer and the machine learning. As we are unsure what variables are key to the health of a hive we collect many properties and we will likely refine down over time as the machine learning has been studied and trained.


# Design constraints
* Power consumption
* Purchase cost
* Mounting either within or external to hive device 

# Connected Hive sensors

Sensor | Purpose | Notes
--- | --- | ---
Internal / external temperature/humidity | Middle of brood box and external box | [Device](https://www.seeedstudio.com/Grove-Temp-Humi-Barometer-Sensor-BME28-p-2653.html)  
Detritis dector|Detection of disease and tipping | Measure reflectivity of bottom of broodbox
Hive weight | Detect peak honey production | [Device](https://www.seeedstudio.com/Load-Sensor-p-1344.html) - [Tutorial](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide)
Top boxes weight | Detect weight of brood box | [Device](https://www.seeedstudio.com/Load-Sensor-p-1344.html) - [Tutorial](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide)
Sound frequency signature | Detect "mood" of the hive | 
Loudness |  | [Device](https://www.seeedstudio.com/Grove-Loudness-Sensor-p-1382.html)
GPS Lat/Long | position of the hive. Issue were found with the sensititvy of the GPS unit. It struggled working in heavy cloud  |[Device](https://www.iot-store.com.au/products/lora-and-gps-shield-for-arduino-long-range-transceiver)
Scales | 4 load sensors connected to a load amplifier. Testing shows the scale are only accurate to about +-0.5Kg. Code requires this library: https://github.com/queuetue/Q2-HX711-Arduino-Library | [Load Cells](https://www.sparkfun.com/products/10245) [Amp](https://www.sparkfun.com/products/13879)


Future sensors include
* QMP detector - drop in level indicates death of queen
* Dead larvae small detector - indicates AFB infection


