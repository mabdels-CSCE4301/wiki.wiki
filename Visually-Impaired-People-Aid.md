# Visually Impaired People Aid

# Team Members:
Omar El Harras
 
Donia Abdelaziz

Ahmed Ahmed

Ali El Sayed

Ali Zidan

# Project idea:
We are creating an embedded system to help visually impaired people navigate without needing a white cane by sensing approaching obstacles. The belt we will use will have multiple sensors that detects obstacles in the 180 degrees in front of the wearer and their distances. Once an obstacles is under the threshold distance the buzzers will start emitting a sound, the frequency of that sound will increase as the distance of the object decreases.

# Project motivation:
Currently visually impaired people must rely on white canes or helper dogs to navigate independently, without other people's help. The issue is that helper dogs are quite expensive, and therefore are outside of the reach of many visually impaired people, and that the white cane could be dropped which would mean that the visually impaired person would have to wait for someone to come and help them to find the cane or to move around. Therefore we wanted to create an embedded system that would allow visually impaired people to move around more easily.

# Hardware components:
•	STM32 board (L432KC), 1 or more

•	Breadboard, 1 or more

•	Cables

•	HC-SR04 sensor, 3 or more

•	Portable power source, 1

•	Belt

•	Passive buzzer, 1


# Software components:
•	STM Cube IDE

•	STM Cube MX

•	µVision IDE - Keil

# Design Diagram:
![EmbeddedProjectDesign](https://user-images.githubusercontent.com/75047331/164745561-d174359f-c464-4637-9b67-45696d2aa02b.PNG)

# Hardware Setup:
![IMG-2422](https://user-images.githubusercontent.com/75047331/168425949-220bf704-63c5-497a-abc2-6d12a211270d.jpg)

# First prototype:

Progress Update:
We have written a code that can handle 3 Ultrasonic sensors, find the minimum distance between the 3 sensors and buzz the buzzer accordingly. We successfully tested the code.

Next Step:
Attaching sensors onto the belt and testing the code and calibrating it based on the test results.

# Second prototype:

Progress Update:
We attached the sensors, buzzers and the STM board to the belt and we successfully tested it.

Next Step:
The buzzer sound is too quiet so we will try to make it louder.

Demo Video Link:
https://drive.google.com/file/d/1E1_nKRRXoEJW6rlucN_z-orAYR1b-wM6/view?usp=sharing

# Final prototype:

Progress Update:
We added an extra buzzer so that the sound was more clear. We also tested the belt in a more real world setting, group member Ali El Sayed walked down the department corridor with his eyes closed, relying on the belt for navigation.

Demo Video Link:
https://drive.google.com/file/d/1FaJuXAE8ZRgQ93hcsdgnMr28tbjL-AHt/view?usp=sharing

# Implementation Details:

Distance sensing:

The distance sensing is done using the Ultrasonic HC-SR04 sensor. We calculate the distance by timing the difference between the rising and falling edge of the echo signal for the sensor. The time taken is divided by 2 and multiplied by the speed of sound to get the distance.

Variable frequency buzzing:

We vary the frequency of the buzzer by passing to the buzzer a PWM wave as the voltage signal, we increase the frequency by decreasing the prescaler value.

Remaining logic:

We calculate the distance of the objects sensed by each sensor in separate timer channels, then we get the minimum distance between the different sensors and based on that distance we choose the buzzer frequency and buzz the buzzer.

# Problems faced and how we solved them:

Handling several sensors:

When we wrote the code for the single sensor we could use the detected IRQ handler in the stm3214xx_it.c file, but we couldn't use this method to handle multiple sensors because we could not differentiate between the different timer channels, therefore a rising edge at channel 1 followed by a falling edge at channel 2 would be considered as an object. Therefore we moved the distance handling code into a interrupt callback in the main.c file, this could handle multiple channels.

Sensor placement:

To choose where we placed the sensors we had to pick the optimum placement to maximize the angle and the range of objects detected. We originally found in the sensor datasheet that each sensor has a detection arc of 60 degrees, therefore we could cover the full 180 degrees in front of the wearer with just 3 sensors. We placed the sensors temporarily at first and we tried multiple position combinations until we found one that detected all objects in front of the wearer.

Wiring and component placement:

We had to place all the components on breadboards to make the project durable. This was an issue as we had to stick multiple breadboards on the small area of the belt. We fixed this issue by choosing the smallest breadboards possible and sticking them using double sided tape. As for the wiring there were a large amount of wires that were protruding from the belt, which made it very difficult to wear or walk around with without anything disconnecting. We solved this issue by tying the wires to the belt, and shortening them as much as possible to decrease the chance of them disconnecting.   

# How can we improve our project:

Sensor type:

The Ultrasonic sensor we used is not extremely accurate, especially at the high or low ends of its stated ranges. It also is very easily affected by wire movement/shaking, both of which alter the sensed distance. We could improve our project by using a superior sensor than the Ultrasonic, for example a LIDAR sensor. We didn't do this because we had difficulty finding sensors other than the Ultrasonic sensor.

Full 360 sensing:

Currently our project can only detect objects in front of the wearer, we did this because it would've been extremely difficult to place and wire another 3 sensors to the back of the belt and also because we would need another STM32 belt, which we didn't have. However, if we used a smaller sensor, like the  LIDAR sensor, or if we found a way to connect the components with wires on the inside of the belt we would be able to add the sensors to the belt to detect the full 360 degrees around the wearer.