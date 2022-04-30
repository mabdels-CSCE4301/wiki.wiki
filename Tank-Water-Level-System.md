# Tank Water Level System

_**Submitted by:**_

1. Joseph Emad Garas(900183201) 

2. Amr Kandil(900181344)

3. Maria Hanna(900181559)

**_Submitted To:_**

Dr Mohamed Abdelsalam

## Project statement:

Our project aims to check the water level using a water depth sensor to give an alert using a buzzer when the water level goes below a specific threshold limit. Also when there is an overflow of water in a water tank it uses the same water depth sensor to detect the water level so that if the water level rises above a certain limit the buzzer will be turned on. The current water depth will be displayed on the LCD 1602 display.

## Motivation:
Water is a universal solvent which plays an important role in everyday life. One main problem in the residential areas is that people run out of water and overflow of water in water tanks because of the excessive supply of water. Users find it difficult to determine the water level in water tanks so that leads to running out of water at times of need. This system prevents wastage of water.

## Software Components:

Stm32CubeMX: 

Our main code runs on this application that runs on the microcontroller and also it is used for the microcontroller configurations.

## Hardware Components:
STM32l432kc MCU

MS5540C Sensor (used to calculate the liquid depth)

LCD 1602

Jumper Wires

Power Supply (USB to Laptop)

Breadboard

USB to TTL

Buzzer

## Design:

<img width="650" alt="Screen Shot 2022-05-01 at 1 39 39 AM" src="https://user-images.githubusercontent.com/78804380/166126121-ad6763d2-db49-470c-818c-984ce17c27cb.png">

## Milestone 3

In this milestone, we worked on the LCD 1602 and tried to use it with our stm32l432kc bord. In our model, the LCD will be used to display the current depth of the water. In this milestone we were just making sure that we can connect with the LCD and can display messages on its screen. We followed the link attached in the references. 

## Stm32cube configurations:

<img width="619" alt="Screen Shot 2022-05-01 at 1 48 30 AM" src="https://user-images.githubusercontent.com/78804380/166126319-3e970bcc-0c86-4b01-89a5-6599515a6357.png">

## Connections:

<img width="628" alt="Screen Shot 2022-05-01 at 1 51 45 AM" src="https://user-images.githubusercontent.com/78804380/166126374-d6022299-39d0-4eb4-9b3e-dfecd617fabb.png">


<img width="650" alt="Screen Shot 2022-05-01 at 1 41 54 AM" src="https://user-images.githubusercontent.com/78804380/166126183-6c493371-67c0-40bd-b700-3a65d0643174.png">

## Main function:

<img width="638" alt="Screen Shot 2022-05-01 at 1 57 58 AM" src="https://user-images.githubusercontent.com/78804380/166126501-4bcaa706-ebd1-4282-9931-b5d837a1e452.png">


## References:
https://nizarmohideen.herokuapp.com/video59


