### nRFdrip Overview
![](https://github.com/mrzign/nRFdrip/blob/master/docs/images/nRFdrip_manual_overview.png)

### Basic functionallity (as of firmware v100a)
- **Stage 1:** When powered on, the nRFdrip first performs a self test and flashes all indicators one by one.
- **Stage 2:** It will start to advertise on Bluetooth, trying to find a host phone to connect to. During this time, the blue indicator is blinking. It lacks the Transmitter ID and therefor the red indicator is solid red, indicating an error state.
- **Stage 3:** When it has successfully connected to a host phone, running xDrip-plus, it will switch from blinking blue to solid blue
- **Stage 4:** The nRFdrip sends a request to the host that it requires the Transmitter ID. Once received the red indicator is no longer lit and it moves on to next stage.
- **Stage 5:** Now the nRFdrip listens for a sensor data package. It will continuously cycle through the four radio frequency bands that the sensor sends out the data packages on. Once it has successfully received a sensor data package it will indicate green.
- **Stage 6:** It will now measure its battery level and send that together with the sensor data to the phone application.
- **Stage 7:** Now it is syncronized with the sensor and it can sleep for almost 5 minutes until it needs to wake up and catch the next data package. It turns off everything, including the indicators.
- **Stage 8:** Zzzz...Zzzz...
- **Stage 9:** Almost 5 minutes have past and it wakes up. It cycles once through the four frequency bands and if a sensor data package is successfully captured it will indicate green.
- **Stage 10:** Measure battery level and turn on the Bluetooth. The blue indicator will blink and it tries to reconnect for 60s to the host phone.
- **Stage 11:** Once connected it will switch to solid blue indication and send the battery level together with sensor data to the phone application.
- **Stage 12:** If no sensor data package was captured, or unsuccessfull in reconnecting to the host phone, it will indicate red. After one second it will turn off everything, including indicators, and goto sleep.

Now Stage 8-12 is repetitively cycled.