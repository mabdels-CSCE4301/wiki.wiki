# Visually Impaired People Aid

# Team Members:
Omar El Harras
 
Donia Abdelaziz

Ahmed Ahmed

Ali El Sayed

Ali Zidan

# Project Idea:
We are creating an embedded system to help visually impaired people navigate without needing a white cane by sensing approaching obstacles. The belt we will use will have multiple sensors that detects obstacles in the 180 degrees in front of the wearer and their distances. Once an obstacles is under the threshold distance the buzzers will start emitting a sound, the frequency of that sound will increase as the distance of the object decreases.

# Hardware components:
•	STM32 board (L432KC), 1 or more

•	Breadboard, 1 or more

•	Cables

•	HC-SR04 sensor, 4 or more

•	Portable power source, 1

•	Belt

•	Sensor container

•	Passive buzzer, 4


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
We added an extra buzzer so that the sound was more clear. We also tested the belt in a more real world setting, group member Ali El Sayed walked down the department corridor with his eyes closed, relying on the belt for naviation.

Demo Video Link:
https://drive.google.com/file/d/1FaJuXAE8ZRgQ93hcsdgnMr28tbjL-AHt/view?usp=sharing