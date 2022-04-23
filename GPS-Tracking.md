# Team Members
* Mohamed Hemdan
* Joseph Boulis
* Menna El Zahar
# Project Idea
The idea is to build an embedded localization system that can be attached to any device (e.g., robots, drones, and many other objects) for tracking purposes. This is to be accomplished through using a GPS sensor for getting the device's location, and a GSM module to send the location data to the cloud (ThingSpeak). The uploaded location will then be plotted on Google Maps.

# System Description

# Hardware Requirements
* 1 SIM808 GPS-GSM-GPRS Module
* 1 GSM Antenna
* 1 GPS Antenna
* 1 3.7V Battery 
* 1 SIM Card
* 1 STM32 NUCLEO-L432KC board

The following image illustrates the SIM808 module connected to a 3.7 battery, GSM Antenna, and GPS Antenna.
![](https://cdn-shop.adafruit.com/970x728/2542-02.jpg)

# Software Requirements
* STM32 CubeIDE
* TeraTerm
* ThingSpeak for IoT Projects
* Google Maps

# Initial Design Diagram

The following diagram represents the initial connections required to implement the GPS Tracking system.
![](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-MnOa5zZz1I8-a47FCJalsFsgOgt6hh4VFuIVnwytDoXU84fsLmKKeQZw0TKt75RJv32VRF9tdSx6NL6RSoGN854zcaUEaVZFaxjfPTh21LOH9h=s1600)