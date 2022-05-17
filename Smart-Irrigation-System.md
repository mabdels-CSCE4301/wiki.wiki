# Team Members
* Omar Eldessouky
* Omar Elsayed
* Dina Bishr
* Mariam Daabis
* Mahmoud A Elshinawy

# Project Idea
Our goal is to build an embedded system that is responsible for performing a smart irrigation system. It monitors the soil moisture using the soil moisture sensor. It will use the sensor to measure the soil moisture and based on a certain threshold, we will be using a water pump to irrigate the desired piece of land. If the soil moisture exceeds the maximum threshold the water pump will stop irrigating the soil to prevent having an excess amount of water that can damage the plants.
The system is an automatic system that doesn’t require a human to intervene with it. Simply because a threshold is set to avoid the soil being excessively moist.
Our system helps farmers or even plant owners to control the watering of their plants without having to do it themselves

# Hardware Requirements
* STM32L432KC
* Soil Moisture Sensor
* Breadboard
* Power Supply
* Wires 
* Resistors
* Bluetooth Module
* Water Pump
* Transistor


# Software Requirements
* STM32 CubeIDE
* TeraTerm

# Initial Design 
Firstly, The Analog Digital Converter of the Nucleo board will be configured, and the soil moisture sensor will be connected to it. A GPIO pin is configured as an output pin, and the water pump will be connected to this pin. Based on the value of the ADC pin, if the value of the ADC exceeded a specific value, the output pin will be set, causing the water pump motor to work and irrigate the land.

# Initial Design Diagram
![design](https://i.postimg.cc/dV80Jm7g/design.png)


The above pictures represent the components of our system. The first picture shows the connection between the moisture sensor and the water pump with the Nucleo board. The second picture represents how the we will have the setup in real life (placing the sensor inside the soil and placing the water pump in a way that allows water to irrigate the soil when needed).


# Initial Prototype
The objective of the first prototype is to show the connection of the humidity sensor with our system. The sensor is connected to the board through the VCC and the GND, and the output pin of the sensor is connected to the ADC pin in the board that is configured at pin A0. The reading of the sensors differs according to the humidity level of the soil. The experiment in the video is done on three different samples. The first one has high level of humidity, the second has a medium level of humidity, while the third one has a very low level of humidity (almost no humidity). When the sensor is immersed in the first sample, it reads a value of less than 1200 approximately, but when it is immersed in the second sample, it reads a value that is greater than 1200 and less than 1700 approximately, and for the third sample it reads a value that ranges between 1700 and 4096. This experiment is illustrated in the video below.

Link: https://youtube.com/shorts/g5AJJOBDE2U?feature=share

# Final Prototype: 
The soil moisture sensor measures the moisture level of the soil and passes the value to the ADC on pin A0 in the Nucleo board where the value is compared with a threshold in a condition (value > threshold). If the condition is true then the value of the gpio output pin becomes 1 (pin PA12) and the transistor that is connected to the gpio output pin acts as a switch and creates a short circuit (when the value of PA12 is 1) that enables the water pump motor to operate and pumps water until the value exceeds the threshold.

Link: https://youtube.com/shorts/bmADEmED0W8?feature=share

# Final Design
Instead of connecting the water pump directly to the pin as we stated in the initial design, we placed a transistor between the pin and the water pump which acts as a switch. When the GPIO output pin is 1 the transistor acts as a short circuit and allows the water pump to work.
![Circuit Diagram](https://i.postimg.cc/wjSSpfbq/circuit-diagram.jpg)

# Full Code
The full code can be found at the following link: https://drive.google.com/drive/folders/1VH0mMngM6qdAlSEMLBueOosA687RfZpc?usp=sharing

# Challenges
* At the beginning, we obtained a 12-volt water pump which did not work as the maximum voltage the board can generate is 5 volts, so we bought another one which works using only 5-volts. 
* Using GPIO output pin to provide the motor with voltage when moisture threshold is exceeded did not get the job done, so we had to use a transistor that acts as a switch between 5v or 0v. 
* Getting the soil and dealing with water was difficult as we created a mess in the class we were experimenting with our project.







