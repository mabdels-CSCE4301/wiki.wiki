# Team Members
* Omar Eldessouky
* Omar Elsayed
* Dina Bishr
* Mariam Daabis
* Mahmoud A Elshinawy

# Project Idea
Our goal is to build an embedded system that is responsible for performing a smart irrigation system. It monitors the soil moisture using the soil moisture sensor. It will use the sensor to measure the soil moisture and based on it, we will be using the Bluetooth module to control a robot to irrigate the desired piece of land. 

# Hardware Requirements
* STM32L432KC
* Soil Moisture Sensor
* Breadboard
* Power Supply
* Wires 
* Resistors
* Bluetooth Module
* Water Pump
* The Pololu TReX Motor Controller
* Dagu Wild Thumper 4WD Chassis


# Software Requirements
* STM32 CubeIDE
* TeraTerm
* Remote Control (Bluetooth Terminal App)

# Initial Design 
Firstly, The Analog Digital Converter of the Nucleo board will be configured, and the soil moisture sensor will be connected to it. A GPIO pin is configured as an output pin, and the water pump will be connected to this pin. Based on the value of the ADC pin, if the value of the ADC exceeded a specific value, the output pin will be set, causing the water pump motor to work and irrigate the land.

# Initial Design Diagram
![Car Motor](https://i.postimg.cc/kg8CvZBt/Whats-App-Image-2022-04-23-at-11-18-34-PM.jpg)
![design](https://i.postimg.cc/VL9QStTj/pic-design-conn.png)


The above pictures represent the components of our system. The first picture is the car or the robot responsible for irrigating the land. The second picture represents the Nucleo Board along with the soil moisture sensor. 
