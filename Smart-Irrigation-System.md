# Team Members
* Omar Eldessouky
* Omar Elsayed
* Dina Bishr
* Mariam Daabis
* Mahmoud A Elshinawy

# Project Idea
Our goal is to build an embedded system that is responsible for performing a smart irrigation system. It monitors the soil humidity using the humidity sensor. It will use the sensor to measure the soil moisture and based on it, we will be using the Bluetooth module to control a robot to irrigate the desired piece of land. 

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
![Car Motor](https://i.postimg.cc/8sQZwFrM/Whats-App-Image-2022-04-23-at-11-18-34-PM.jpg)
![car dagu motor](https://i.postimg.cc/Hs9N32BL/Whats-App-Image-2022-04-23-at-11-20-21-PM.jpg)

