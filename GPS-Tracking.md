# Team Members
* Mohamed Hemdan
* Joseph Boulis
* Menna El Zahar
# Project Idea
The idea is to build an embedded localization system that can be attached to any device (e.g., robots, drones, and many other objects) for tracking purposes. This is to be accomplished through using a GPS sensor for getting the device's location, and a GSM module to send the location data to the cloud (ThingSpeak). The uploaded location will then be plotted on Google Maps.

# Initial Hardware Requirements
* 1 SIM808 GPS-GSM-GPRS Module
* 1 GSM Antenna
* 1 GPS Antenna
* 1 3.7V Battery 
* 1 SIM Card
* 1 STM32 NUCLEO-L432KC board

The following images illustrates the SIM808 module connected to a 3.7 battery, GSM Antenna, and GPS Antenna.
![](https://cdn-shop.adafruit.com/970x728/2542-02.jpg)

The following two images illustrate the SIM808 Module from front and back.
![](https://cdn-shop.adafruit.com/970x728/2542-05.jpg)  ![](https://cdn-shop.adafruit.com/970x728/2542-04.jpg)


# Software Requirements
* STM32 CubeIDE
* TeraTerm
* ThingSpeak for IoT Projects
* Google Maps

# Initial Design Diagram

The following diagram represents the connections required to implement the GPS Tracking system.
![](https://lh4.googleusercontent.com/zuxHZUZKVNXzJvIulwHBbebxVHp2RFfiX3KsY08U71BWML6y4ALvj10JRcqP-R0eNj1XkZ7L2AxBzwVjGLORMezJZ0J_Ps55tQ0UVGXsrpT73yiztvFYBTDax76SnLtkQBjBdyXF)

In this Diagram, the SIM808 module is connected to UART1 of the STM32 nucleo board via its TX and RX pins (D1 and D0, respectively). 
A 3.7 battery, GSM Antenna, and GPS Antenna are also connected to the SIM808 module through the illustrated pins.

# First Prototype
In this phase, the above hardware components were being tested as follows:
1. checking if GSM Module is working using AT commands 
2. checking if GPS is communicating coordinates to the GSM module.

We used the nucleo board to send the AT commands to GSM module. Unfortunately, the SIM808 GPS-GSM-GPRS Module did not function. It even failed to respond to "AT" command. No data were received.
Therefore, we used another GSM module (ROHS 800C GSM-GPRS-BT shield) and intended to use Satellite data (using RSSI signals) instead of GPS. Also, we used another STM32 NUCLEO board of number F303K8.

We connected TX of GSM module with RX of nucleo board, RX of GSM with TX of nucleo board, GND and VCC of GSM with GND and 5V of nucleo, and a 3.7 battery with GSM. Then, we sent AT commands from nucleo board to GSM module, and it worked fine. Also, we inserted the SIM card and tried contacting it using AT commands of calls and it was working properly. 

# Second Prototype
This is more of a software phase.
In this phase, we created a ThingSpeak account and established a channel with the two fields needed to communicate the Satellite data in the form of Longitude and Latitude. We used MATLAB to plot the received data on maps (just a snippet of the location), and used Java script with Google Maps and ThingSpeak APIs to plot a live location.
Our mission now is to be able to actually send the data from GSM module to ThingSpeak in the first place.

# Final Prototype
In the final phase, we managed to send Satellite data (using RSSI signals) to ThingSpeak. This is done through sending a specific sequence of AT commands to establish a TCP connection and send Longitude and Latitude through a GET request.

# Full Code 
https://drive.google.com/drive/folders/1fYAEOvQGCm2GnaPh5HqQm9Fve6Lk8gcW?usp=sharing

# References
https://www.sparkfun.com/datasheets/Cellular%20Modules/AT_Commands_Reference_Guide_r0.pdf
https://www.induo.com/wp-content/uploads/2014/03/at-kommandon-conel-router.pdf
https://how2electronics.com/send-gsm-sim800-900-gprs-data-thingspeak-arduino/

