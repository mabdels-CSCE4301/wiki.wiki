# Team Members:
**Menna Tageldien**

**Yassin Walid**

**John Gamal**


# Project description:
With the increased usage of health equipment in gyms, there is an increased risk of getting a heart attack or an unregulated heart function, especially for people of older age. Our project aims at introducing an alarm that the user can wear while he is around the gym so that they can monitor their heart status. The device would keep track of the user’s heartbeat rate, collecting the data and saving it into the cloud and firing an alarm if any irregulation was detected, to inform the other people of the gym to help with this emergency. The device would also send an email to the user’s emergency contacts in order to attend to the scene. 

The project is currently implemented for gym use but can be extended to home use as well as other closed areas. The extension to open areas would require integrating a location detecting module of some sorts which we believe is a step far ahead in the future. 



# Hardware Components:
 * STM32L432KC
 * Heart rate sensor - ECG Module AD8232
 * Wi-Fi module - NodeMCU Based ESP8266 Development Kit
 * Wires
 * Buzzer
 * Bread board


# Software components:
 * STM CubeIDE
 * ThingSpeak
 * TeraTerm

# Initial Design:

![Blank diagram](https://user-images.githubusercontent.com/57011308/164908934-e34e1b63-ee65-444c-accd-407b0bc4bca1.png)



# First Prototype:

In this milestone, we wrote the code for the project and tested some of its functionalities to make sure it is working as expected. Since we still did not have access to the wifi module, we could not test the cloud functionality yet, so we are aiming at testing it in the next milestone. As for the heart rate sensor, we tested its part of the code using a potentiometer, since it produces an analog signal similar to the heart rate sensor. Using this potentiometer, we were able to test the analog to digital conversion and the alarm functionality, where a buzzer goes off when the sensor reading goes above a certain threshold, signifying that the heart rate of the person is dangerous and that they need medical assistance.

Link for first prototype demo: https://drive.google.com/drive/folders/116t7-BvygIgo_qdaVKX7EyjBcumqv7Lo?usp=sharing


# Second Prototype:
In this milestone, we managed to get the full materials. We also succeeded in sending numbers from 0 to 10 through the NodeMCU Based ESP826 module. The program writes a new value to thingspeak every 15 seconds. We also discovered that we will not need to use the nucleo board to connect the sensor to the Wi-Fi module since we can directly connect the heart rate sensor to the NodeMCU module. Thus, we have successfully implemented the functionality of sending data to thingspeak. In the next milestone, we will integrate what we have done in this milestone and add to it the functionality of reading data from the heart rate sensor. We will also need to add the functionality of the buzzer to alert the user if the heart rate exceeded some limit.

![WhatsApp Image 2022-05-18 at 1 47 17 PM (1)](https://user-images.githubusercontent.com/57011308/169032132-76b18a0b-0f8e-4c66-a13a-193af9b600d2.jpeg)

# Final Milestone:
We successfully implemented all the functionalities in this project. The embedded system we have built reads the heart rated of a person. It sends the average of 10 heart rate readings to thingspeak. If the average reading exceeds 130 BPM, the buzzer is powered to notify the user. The program tries to write a new value to thingspeak every 30 seconds. When the data is received, we print "Channel is updated Successfully" to indicate a new value is added. Thingspeak also sends an alert email if it reads heart rate above 130. Below is a screenshot of the email.

![WhatsApp Image 2022-05-18 at 1 55 59 PM](https://user-images.githubusercontent.com/57011308/169033169-5b589d72-41b0-4557-929d-90eda8a71811.jpeg)

This is our final circuit.

![WhatsApp Image 2022-05-18 at 1 51 39 PM](https://user-images.githubusercontent.com/57011308/169032677-2196be29-c8f3-465e-a216-3ae4ecac4672.jpeg)

# Demo:
https://drive.google.com/file/d/1YnGqL230fhEegab0TUBHCttQpqF6ocsf/view?usp=sharing


# Code for the second prototype:
[ttps://ideone.com/vqUKGv](https://ideone.com/vqUKGv)


# Code for the final milestone:
https://ideone.com/OOk3Ga

# References:
https://how2electronics.com/ecg-monitoring-with-ad8232-ecg-sensor-arduino/
