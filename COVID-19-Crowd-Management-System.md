# Overview: COVID-19 Crowd Management System

The idea of this project is to build and implement a crowd management system in large public/private premises to control and monitor the number of people entering and exiting the premises to ensure the public safety of people, especially in global health crises such as COVID-19, in addition to measuring the body temperature. Users can request real-time information and statistics on the number of people using a social networking application (WhatsApp).

![image](https://user-images.githubusercontent.com/49607596/168570096-cb128ad7-98bb-4842-b333-cdf12cf4cad4.png)


***
# Project Team:

* Abdallah Abdelnaby
* Mohamed Zaieda
* Rovan Adham
* Youssef Zoheiry
* Youssef Beshir

# Hardware Requirements (In progress):
* STM32L432KC
![](https://cdn.shopify.com/s/files/1/0672/9409/products/NUCLEO-L432KC_1024x1024.jpg?v=1631153932)
* PIR Motion Sensor HC-SR501 
![](https://5.imimg.com/data5/GT/VU/MY-66278010/hc-sr501-pir-motion-sensor-500x500.jpg)
* ESP32 (WiFi Module)
![](https://media.elektor.com/media/catalog/product/cache/9cc822bfc6a57f9729d464b8b5e0e0df/j/o/joy-it-nodemcu-esp32-development-board.png)
* Green and Red LEDs
![](https://previews.123rf.com/images/photoman/photoman0907/photoman090700124/5173280-green-red-led-close-up-shot.jpg)
* Contactless Infrared Thermometer Module - MLX90614.
![](http://cdn.shopify.com/s/files/1/0672/9409/products/MLX90614_infrared_thermometer_large.jpg?v=1591884237)
* Jumper Wires
![](https://upload.wikimedia.org/wikipedia/commons/5/5c/A_few_Jumper_Wires.jpg)
# Software Requirements:
* STM32CubeIDE
* WhatsApp Mobile Application
* ThingESP
* Twilio
* TeraTerm/Serial/PuTTY
* Arduino IDE



# Initial System Design:
![image](https://user-images.githubusercontent.com/49607596/163704625-507bb0db-3dcf-4bf1-a001-f5ce1426c8ef.png)

# System Use Case:
![image](https://user-images.githubusercontent.com/49607596/163706102-9a463473-8e92-43aa-9a12-09ba02402845.png)

The use case shows how will users interact with the system. User1 enters the premise after passing by the infrared contactless temperature sensing point, 2 LEDs indicate if the person's body temperature is within the safe range or not. Since the premise's max. capacity is 5 persons, the user can request information and statistics about the number of people who entered, exited, and are currently on the premise. User2 can ask the Telegram bot about the current number of people in the premise before entering, in addition to the average body temperature.
A buzzer will start beeping once the capacity is reached.


# Prototype #1:
In this milestone, we have tested the components that we are going to use in this project, to ensure that it meets the requirements and can be integrated.


When it comes to the PIR motion sensor setup, we used two PIR motion sensors that required power, GND, and output port connected to one of the interfacing modules in the Nucleo board. For the entrance sensor, we used UART 1 to increase a counter which will represent the number of people in the mall. On the other hand, for the exit sensor, UART 2 is used which is whenever triggered the counter is decremented. This process is done using interrupts of course. For the sake of the prototype, a LED is used to showcase the change in the counter by changing the delay.

Video Link for the PIR motion sensors demo: https://youtube.com/shorts/tmzkYbuTjeI

Regarding the ESP32 Wifi module that will be used for HTTP communication with Telegram APIs. We have tested scanning the available Wifi Connections nearby the module. We have also tested the communication between the module and Telegram Bot, as shown below in the screenshot, however, there is a delay between sending and receiving the message, in addition to dropping some commands, we are investigating this issue and will be working on it till the next milestone.


# Prototype #2:

In this prototype, we were able to interface the ESP32 with Whatsapp since we found interfacing with Telegram is not compatible with all mobile phones, as it lags when iPhones are used with ESP32. ThingESP and Twilio were used to provide a Whatsapp number to communicate with the board and manage the HTTP requests between the board and Whatsapp. The code is ready to be interfaced with STM32L432KC Board for communication

Below are screenshots for switching the LED On and Off using Whatsapp.
<img width="335" alt="Screen Shot 2022-05-01 at 2 33 29 PM" src="https://user-images.githubusercontent.com/49607596/167261114-76bbe5ee-4156-4e96-adcb-783a9d3403ba.jpg">
<img width="335" alt="Screen Shot 2022-05-01 at 2 33 29 PM" src="https://user-images.githubusercontent.com/49607596/167261118-1dc5c2b9-2044-4dc1-8f68-98f9669cd6ab.PNG">

# Current Progress:
We are currently developing the code for interfacing with the temperature sensing part for the LM35 till we acquire the needed temperature sensor. 

The IR Contactless Temperature is now working and integrated with the LED.


# Final Prototype:
The final prototype consists of two parts:

* MLX90614 communicating with the ESP32 board and the Two indicating LEDs [Green and Red].
* STM32L432KC board communicating with the ESP32 board and the two PIR motion sensors.

The PIR motion sensors (incrementing and decrementing sensors) communicate with the STM32L432KC Nucleo board through GPIO Pins which get triggered when someone passes by the sensors. A counter gets incremented or decremented according to the motion sensor it passes by. The counter value is passed to the ESP32 board through UART2. 

The second part of the project is using the Contactless Infrared Thermometer Module - MLX90614 to measure the body temperature. The user will be asked to place his finger close to the sensor to measure his/her body temperature before entering the desired premise. Two LEDs will be used to indicate the user's body temperature. A red LED will turn on when the user's body temperature exceeds 37.9 degrees celsius, otherwise, a green LED will be turned on indicating a safe body temperature reading.

## Circuitry:

![image](https://user-images.githubusercontent.com/49607596/168880170-e225fb9c-04ad-4c02-a38d-0f71e47c1e28.png)

## STM32CubeIDE Configurations & Code:
Code Link: https://drive.google.com/drive/folders/1HqiOHVDv2rScY_7YF6OavKXzMD4ZcqqS?usp=sharing
## Arduino IDE Configurations & Code:
Arduino has been used in the project in configuring and running the ESP32 Wifi Module and configuring and running the Contactless Infrared Thermometer Module - MLX90614. 

The following libraries were installed in Arduino IDE to configure the ESP32 Module and the Contactless Infrared Thermometer Module - MLX90614:

* Adafruit MLX
* ESP32
* ThingESP

Code Link: https://drive.google.com/file/d/16ylGlSvIto8L5xLbqtjv3TSYYy3n8Bqx/view?usp=sharing
## Video Demo:
https://drive.google.com/file/d/1c_BcdRc3MPh9sIfrmGcqOEj6FWhmDXP9/view?usp=sharing
# References:
https://www.arduino.cc/
https://thingesp.siddhesh.me/
https://www.twilio.com/

