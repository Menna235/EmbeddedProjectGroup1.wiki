# Embedded Systems - Project1: Street light Automation System

## Authors:
* Fatima Hassan - https://github.com/fatimahassann 
* Menna Ghalwash - https://github.com/Menna235
* Salma Aly- https://github.com/S-MAly
* Akram Aziz - https://github.com/akramazizz

## Motivation
Traditional streetlights consume large amounts of energy and require ongoing maintenance. In addition, they do not offer any modifications regarding the brightness of the light. That’s why we need a smart lighting system where the lights are turned on only when needed and adjusted according to the time of the day. 

## Solution
We aim to apply our knowledge from the Embedded Systems course in this project, which involves the following:
* Using motion sensor to detect vehicle movement
* Calculating the speed of the vehicle to light the lamp beforehand
* Balancing the light brightness to consume the minimum needed energy
 
## Components
  ### Hardware Components
* STM32 Nucleo-32: STM32L432KC

![stm32l432](https://user-images.githubusercontent.com/64085224/201795799-b56c5de4-2f86-414d-91f0-b9eb324c88ba.png)

* Light Dependent Resistor (LDR) Sensor


![LDR-Resistor](https://user-images.githubusercontent.com/64085224/201795497-859e728b-f056-4102-80f1-7b9ae2fe8ae0.png)


* LEDs

![68747470733a2f2f352e696d696d672e636f6d2f64617461352f444e2f53452f4d592d333239393238392f356d6d2d6c65642d6c696768742d656d697474696e672d64696f64652d353030783530302e6a7067 ](https://user-images.githubusercontent.com/64085224/201795173-47646bdd-0995-4ba8-93cf-7180681ad7a8.png)


* Infrared Obstacle Detection Sensor: FC51

![ir](https://user-images.githubusercontent.com/64085224/201795929-3624a8ce-3aa4-47c9-8615-59259a99c40a.png)

##### or
* Passive Infrared (PIR) Motion Sensor: HC-SR501

![Passive ](https://user-images.githubusercontent.com/64085224/201796103-ad59a94a-0387-4697-9464-c064ed69e2e5.png)


### Software Components
* Keil uVision 5
* STM32CubeMX

## Architecture


![schematic](https://user-images.githubusercontent.com/64085224/201796614-2b2f0693-2be6-4449-be44-296598c3637e.png)

## Demo 1
In this stage, we were able to build the system that simulates the traffic lights system, it includes: 
- 4 motion sensors
- 4 LEDs
- 1 LDR

Circuit: 
![IMG_1471](https://user-images.githubusercontent.com/67049313/204612294-c49748c2-bf21-408e-a750-14428409193a.jpg)

Link to demo: 

https://drive.google.com/drive/folders/1Ns9d52jxVbqeJSwAlhIhqGWH6Cog8akU?usp=share_link
