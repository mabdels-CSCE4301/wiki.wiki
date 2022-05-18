# Motivation:
If one wants to activate an electronic device, our embedded system helps make such a process a lot easier. By using a sound impact sequence, the user can activate whichever embedded system he/she wants if the embedded system is integrated within such a device. This helps mainly the visually impaired people but helps a lot more than them. In the era of covid, people tend to not touch most things or if they do they sterilize their hands right after, with our system this problem is solved as no physical interaction between the user and the device. 

# System Description:
With the increased demand for security systems, people are looking for secure and easy ways to access their homes. Our goal is to develop an embedded system to lock and unlock doors based on the sound impact sequence that the user defines. The system will open the door for a period of 5 seconds if the sequence entered matches the saved one, otherwise, the door will remain locked, the alarm will go off, and the homeowner will be notified. Our system will provide homeowners with a reliable and relatively inexpensive system that enables them to quickly and safely access their property. This system can be used in multiple ways other than acting as a lock, for example, it could be used to activate electronic devices in which this circuit can be integrated, basically any embedded system. Moreover, a unique sequence can be given to each task, for example, one clap can activate the AC, two claps can activate the light system, three claps can activate the sound system, etc…   

# Team Members:
* Abdelrahman Abouzeid - 900181004
* Abdelrahman Elgammal - 900181126
* Marawan Ibrahim - 900170426

# Hardware Requirements:
* STM32L432KC (MCU)
* Sound Impact Sensor
* Active Buzzer
* Bluetooth Module 
* Servo Motor (for locking mechanism)
* Android Mobile Phone
* LED

![image](https://user-images.githubusercontent.com/59910466/169147026-ee114c2e-be00-4f57-8c5c-fd79b3758933.png)
![image](https://user-images.githubusercontent.com/59910466/169147178-1951c659-25a4-4945-851f-ca466bdcf445.png)
![image](https://user-images.githubusercontent.com/59910466/169147245-6fb13122-6b6a-42ea-9852-76f1b200012d.png)

# Software Requirements:
* STM32CubeMX
* Keil μVision
* Arduino Bluetooth Controller Application (on android device)
* TeraTerm

# System Design:
<img width="713" alt="Screen Shot 2022-05-18 at 5 11 38 PM" src="https://user-images.githubusercontent.com/59910466/169147569-4b3ca00a-ad84-4240-9be5-7866fbfe0f1a.png">

# Circuit:
![IMG_2360](https://user-images.githubusercontent.com/59910466/169147679-20b71676-af30-4ddc-8461-d52383777fdc.jpg)

# IOC Configuration:
![WhatsApp Image 2022-05-18 at 5 32 19 PM](https://user-images.githubusercontent.com/59910466/169147734-a058e4e5-e0b7-4ed7-b13d-f9f693601773.jpeg)

# First Prototype:
For the first prototype, we have decided to implement the impact sound detection using the sound impact sensor integrated with the Nucleo board. In this system, we tested the sound impact sensor by putting a standard sequence in the code itself. This sequence of high sound impacts is then inputted by the user and we check if the sequence is correct or not, if not the buzzers gives out an alarm and the LED blinks to indicate that the input given by the user is not as the pre-defined one and an error message appears on teraterm, if the sequence inputted is correct, a success message appears on teraterm.  

# Second Prototype:
For the second prototype, we have added a servo motor that is connected to the Nucleo board,  which is connected to the sound impact sensor. In this system, the initial sequence is inputted by the user through teraterm and then the user tests the system by inputting the right sequence and checking what the servo motor does in return. It is noticed that the servo motor is activated and opens for 5 seconds and then softly closes the door automatically. In the case of a wrong sequence input, the alarm goes off and the LED blinks.
* Link for Second Prototype [Demo](https://drive.google.com/drive/folders/16L3x3am7YqWWTPaVkNAkLMSaxkuwRZVY?usp=sharing). 

# Final Prototype:
In the final prototype, we switched from using teraterm to using an android phone as our interface. The system is initialized by asking the user to input the initial password through the android phone terminal, for security reasons. Then the system asks if the password is needed to open the door or if the user wants to update the password. If the user selects to open the door, the system starts checking the sound impact sequence. If the password is entered correctly, the servo motor opens for 5 seconds then soft closes. If the password is incorrect, the alarm goes off and the LED blinks. 

Demo:
* Link for final [Demo](https://drive.google.com/drive/folders/16L3x3am7YqWWTPaVkNAkLMSaxkuwRZVY?usp=sharing).
* Link for source code [repo](https://github.com/aabuzaid2/Embedded-Systems-Project.git).
