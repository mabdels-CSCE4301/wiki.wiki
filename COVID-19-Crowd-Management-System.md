# Overview: COVID-19 Crowd Management System

The idea of this project is to build and implement a crowd management system in large public/private premises to control and monitor the number of people entering and exiting the premises to ensure the public safety of people, especially in global health crises such as COVID-19, in addition to measuring the body temperature. Users can request real-time information and statistics on the number of people and the average body temperature using social networking applications (Telegram).


***
# Project Team:

* Abdallah Abdelnaby
* Mohamed Zaieda
* Rovan Adham
* Youssef Zoheiry
* Youssef Beshir

# Hardware Requirements (In progress):
* STM32L432KC
* PIR Motion Sensor
* ESP32 (WiFi Module)
* Green and Red LEDs
* Contactless Infrared Thermometer Module - MLX90614.
* Jumper Wires

# Software Requirements:
* STM32CubeIDE
* Telegram
* TeraTerm

# Initial System Design:
![image](https://user-images.githubusercontent.com/49607596/163704625-507bb0db-3dcf-4bf1-a001-f5ce1426c8ef.png)

# System Use Case:
![image](https://user-images.githubusercontent.com/49607596/163706102-9a463473-8e92-43aa-9a12-09ba02402845.png)

The use case shows how will users interact with the system. User1 enters the premise after passing by the infrared contactless temperature sensing point, 2 LEDs indicate if the person's body temperature is within the safe range or not. Since the premise's max. capacity is 5 persons a notification will be sent to users on telegram alarming the users. User2 can ask the Telegram bot about the current number of people in the premise before entering, in addition to the average body temperature.

