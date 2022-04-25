# Team Members
* Mohamed Hemdan
* Joseph Boulis
* Menna El Zahar
# Project Idea
The idea is to build an embedded localization system that can be attached to any device (e.g., robots, drones, and many other objects) for tracking purposes. This is to be accomplished through using a GPS sensor for getting the device's location, and a GSM module to send the location data to the cloud (ThingSpeak). The uploaded location will then be plotted on Google Maps.

# Hardware Requirements
* 1 SIM808 GPS-GSM-GPRS Module
* 1 GSM Antenna
* 1 GPS Antenna
* 1 3.7V Battery 
* 1 SIM Card
* 1 STM32 NUCLEO-L432KC board

The following images illustrates the SIM808 module connected to a 3.7 battery, GSM Antenna, and GPS Antenna.
![](https://cdn-shop.adafruit.com/970x728/2542-02.jpg)

The following image illustrates the SIM808 Module from front and back.
![](https://cdn-shop.adafruit.com/970x728/2542-05.jpg)  ![](https://cdn-shop.adafruit.com/970x728/2542-04.jpg)


# Software Requirements
* STM32 CubeIDE
* TeraTerm
* ThingSpeak for IoT Projects
* Google Maps

# Initial Design Diagram

The following diagram represents the connections required to implement the GPS Tracking system.
![](https://lh4.googleusercontent.com/c-jRLs368bGuSi2GdGbh7fDuczmQXoI45MHCHS9VnVSgkNVairXok3kgWsqTM7XJyWpGG7CjsacD_qr0KvgCCFSydMA_vLc3PwJFUQkF4FEBHrjgeSnnloReq5z1Gpx79n59mWCy)
![](https://lh4.googleusercontent.com/zuxHZUZKVNXzJvIulwHBbebxVHp2RFfiX3KsY08U71BWML6y4ALvj10JRcqP-R0eNj1XkZ7L2AxBzwVjGLORMezJZ0J_Ps55tQ0UVGXsrpT73yiztvFYBTDax76SnLtkQBjBdyXF)

In this Diagram, the SIM808 module is connected to UART1 of the STM32 nucleo board via its TX and RX pins (D1 and D0, respectively). 
A 3.7 battery, GSM Antenna, and GPS Antenna are also connected to the SIM808 module through the illustrated pins.
