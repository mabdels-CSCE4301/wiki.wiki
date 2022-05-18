## Members:

Ali Ghazal

Omer Moussa

Abdelhakim Badawy

Mahmoud Elsayed

Yahya Saad

# Introduction

## Project Description
In this project, we will create a voice controlled Dagu Thumper. That is, using simple commands, we will be able to control the direction, speed, and duration of the action taken by the Thumper. The interpretation of the voice commands will be done by an AI model, pretrained on similar data. Further, the Thumper will be acknowledging/confirming the received command by saying out loud what it is going to do. 

## Motivation
1. Accelerating research in the field of autonomous cars and smart vehicles.
1. Easier to use.
1. The concept could be widely used in toy industry where users can communicate with their vehicles using voice commands which can accelerate their verbal skills.


### Sample input:

Person saying “Go forward”
Action:

Decoding the input

direction  = forward

### Output:
Motors output: all motors rotating in the forward direction for X seconds

## Block Diagram:

![download](https://user-images.githubusercontent.com/36103154/164947841-018d0444-e496-43e4-b3a6-fc11f0a48243.png)

Proposed solution
1. Voice-controlled Dagu Thumper with the following features: 
1. Ability to decode basic movement commands where the interpretable vocabulary set is “Forward, Backward, Right, Left”. 
1. Communicating with server station be it a PC and/or a smartphone that supports Bluetooth.
1. Have a safety measure, where approaching a barrier – the threshold distance at which the car stops could be called x – should stop the car automatically. An ultrasonic sensor should be used for this matter. Moreover, a warning LED is set if a barrier is at a distance that is less than x.


## Needed Hardware Components 

* Nucleo Board L432KC
The board belongs to the STM32L432xx microcontroller family which is based on Arm Cortex M4 32-bit RISC processor core operating at clock frequencies up to 80 MHz. The board is used as the microcontroller that receives the processed commands from the server and control the Dagu Thumper. A typical use case could be as follows. The user says the command “forward”. The command is decoded at the server point – using the machine learning model described in the system block diagram - and then this high-level command is resolved at the Nucleo Board point to move the motors with a specified and direction based on the given command. Moreover, the Nucleo Board employs interrupts to process input coming from the ultrasonic sensor and react accordingly. 

![Picture1](https://user-images.githubusercontent.com/36103154/169007178-ce208d88-2fad-4d20-83e9-49f8586c88af.png)

* Breadboard

Breadboards allows for quick creation of temporary electronic circuits. It allows easy use of experimental circuitry due to the simple structure and geometry of its underlying wiring. 

![Picture2](https://user-images.githubusercontent.com/36103154/169007336-2580f0cd-c301-415c-8851-f397349ba38b.jpg)


* Dagu Thumper &  Polulu TReX

The Dagu Wild Thumper 4WD Chassis is a rugged 4-wheel drive thumper that has an independent suspension of its wheels. The thumper’s dynamics is supported by 4 DC motors, one for each wheel. The Dagu connects to the microcontroller using an asynchronous serial link. The basic commands supported in this project are: 
1. Forward. 
Command Packets: 0xC2 0x40, 0xCA 0x40. 
These should drive the thumper forward with 50% of the maximum speed. It is noteworthy that the velocity transmitted in this command is calibrated to account for any discrepancy between the advised values on the datasheet and the values that should be used in real demonstration based on surface friction and other factors. 
1. Backward
Command Packets: 0xC1 0x40, 0xC9 0x40.
1. Right
To move right the leftmost DC motors are given a speed while the rightmost are given either a very low speed or none. This allows the right side of the thumper to be a pivot for rotational motion.
1. Left
To move left the rightmost DC motors are given a speed while the leftmost are given either a very low speed or none. This allows the left side of the thumper to be a pivot for rotational motion.
1.	Stop
A velocity with magnitude 0 is passed to the thumper’s driver.

* Microphone

## 

# Phase 1:

1.  STM32CubeIDE


STEM32CubeIDE is a part of the STM32Cube software ecosystem. It is an advanced C/C++ development platform with the following features: 

1.	Code editing
1. Peripheral configuration and code generation
1. Code compilation
1. Debug features

It is based on the following software frameworks: 

1. Eclipse/CDT framework
1. GCC toolchain for development
1. GDB for debugging



Updatad Design:







