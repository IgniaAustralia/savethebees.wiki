The data gateway is responsible to receive radio signal (i.e. [LoRaWAN](https://www.thethingsnetwork.org/docs/lorawan/)) from sensors, extract the data and send it to the [edge device](https://github.com/IgniaAustralia/savethebees/wiki/Edge-device-component) using the correct protocol (i.e. MQTT). 

## Design Decisions
Since sensors are deployed to each hives on remote sites, low battery consumption become an important requirement. In addition, internet connection is not guaranteed. Therefore, a radio technology known as LoRaWAN is adapted to allow wireless transmission of data to a centralised, AC-Powered LoRaWAN gateway for further processing. The gateway can then extract the data from the radio signal, package it up and forward it to the next destination (ideally an [edge device](https://github.com/IgniaAustralia/savethebees/wiki/Edge-device-component)) using common protocol such as HTTPs or MQTT.

## Works Completed
- We have configured the [Dragino LG01](http://www.dragino.com/products/lora/item/119-lg01-s.html) gateway on a wifi network with internet access.
- To customise the behaviour of the gateway, such that data can be extracted from radio signal and forwarded, logic need to be programmed using a c-like language known as [Arduino Sketches](https://www.arduino.cc/en/Tutorial/Sketch)
- A work in progress ([Arduino Sketch](https://github.com/IgniaAustralia/savethebees/tree/master/src/Devices/LoRaWan-Arduino-Gateway)) is developed to do the followings:
  - extract sensor data and print in to the console output
  - send mock data to Azure IoT Hub and seeing it landed in a Blob Storage

## TODO
- Ideally the data should be sent to the [edge device](https://github.com/IgniaAustralia/savethebees/wiki/Edge-device-component) in proper format such that additional offline processing can be applied before forwarding the final data into Azure IoT Hub.

- However, due to technical challenge and time limitation, a temporary WebApi solution known as the ([Device Data Proxy](https://github.com/IgniaAustralia/savethebees/tree/master/src/Edge)) was developed as a workaround helper to send data to Azure IoT Hub.

- Currently the Sketch can extract data from the radio into a data frame and send mock data to the Device Data Proxy and seeing the mock data landed in Azure IoT Hub. The reason of sending mock data is because the data frame is not in a ready format that could be sent. Therefore, the remaining work here would be to fix the Sketch to package the data frame in the correct format as the mock data.

- Furthermore, instead of sending data to the proxy, the Sketch logic need to be changed to send the data to an [edge device](https://github.com/IgniaAustralia/savethebees/wiki/Edge-device-component) for a number of advantages such as buffering and offline pre-processing etc.