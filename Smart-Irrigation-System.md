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



# Prototype
The objective of the first prototype is to show the connection of the humidity sensor with our system. The sensor is connected to the board through the VCC and the GND, and the output pin of the sensor is connected to the ADC pin in the board that is configured at pin A0. The reading of the sensors differs according to the humidity level of the soil. The experiment in the video is done on three different samples. The first one has high level of humidity, the second has a medium level of humidity, while the third one has a very low level of humidity (almost no humidity). When the sensor is immersed in the first sample, it reads a value of less than 1000 approximately, but when it is immersed in the second sample, it reads a value that is greater than 1000 and less than 1700 approximately, and for the third sample it reads a value that ranges between 1700 and 4096. This experiment is illustrated in the video below.

Link: https://youtube.com/shorts/g5AJJOBDE2U?feature=share

# Final Circuit Explanation: 
The soil humidity sensor measures the humidity of the soil and passes the value to the ADC on pin A0 in the Nucleo board where the value is compared with a threshold in a condition (value > threshold). if the condition is true then the value of the gpio output pin becomes 1 (pin PA12) and the transistor that is connected to the gpio output pin acts as a switch and creates a short circuit (when the value of PA12 is 1   )  that enables the water pump motor to operate and pump water until the condition becomes false. 

Link: https://youtube.com/shorts/bmADEmED0W8?feature=share

![Circuit Diagram](https://i.postimg.cc/wjSSpfbq/circuit-diagram.jpg)

# Full Code
The full code can be found in the following link: https://drive.google.com/drive/folders/1VH0mMngM6qdAlSEMLBueOosA687RfZpc?usp=sharing








