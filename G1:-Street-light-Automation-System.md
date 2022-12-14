# Embedded Systems - Project1: Street light Automation System

## Authors:
* Fatima Hassan - https://github.com/fatimahassann 
* Menna Ghalwash - https://github.com/Menna235
* Salma Aly- https://github.com/S-MAly
* Akram Aziz - https://github.com/akramazizz

## Motivation
Traditional streetlights consume large amounts of energy and require ongoing maintenance. In addition, they do not offer any modifications regarding the brightness of the light. That’s why we need a smart lighting system where the lights are turned on only when needed and adjusted according to the time of the day and according to traffic. 

## Solution
We aim to apply our knowledge from the Embedded Systems course in this project, which involves the following:
* Using motion sensor to detect vehicle movement
* Using a sensor to detect day light presence
* Balancing the light brightness to consume the minimum needed energy

## Features
We aim to provide a smart street light system for highways. 
The system functioning objective is as following :  

* Detects motion of vehicle 
* If daylight is not detected street light is lit  
* If all sensors are detecting motion and no daylight , the system decreases the average light intensity of street lights


## Scope
This will be implemented on: 
* Long highways with specific speed limit
* Intercity roads, which usually not busy.

 
## Components
  ### Hardware Components
* STM32 Nucleo-32: STM32L432KC

![stm32l432](https://user-images.githubusercontent.com/64085224/201795799-b56c5de4-2f86-414d-91f0-b9eb324c88ba.png)

* Light Dependent Resistor (LDR) Sensor


![LDR-Resistor](https://user-images.githubusercontent.com/64085224/201795497-859e728b-f056-4102-80f1-7b9ae2fe8ae0.png)


* LEDs

![68747470733a2f2f352e696d696d672e636f6d2f64617461352f444e2f53452f4d592d333239393238392f356d6d2d6c65642d6c696768742d656d697474696e672d64696f64652d353030783530302e6a7067 ](https://user-images.githubusercontent.com/64085224/201795173-47646bdd-0995-4ba8-93cf-7180681ad7a8.png)


* IR Obstacle Avoidance Sensor 

![IR png](https://user-images.githubusercontent.com/64085224/204638106-9c1b9425-fe29-4428-ab24-4bef672cc762.png)

* 15K ohms Resistor


![Screenshot 2022-11-29 221501](https://user-images.githubusercontent.com/64085224/204638581-dda1c9d9-3a2f-4a7f-918c-12f3851e1e7d.png)


### Software Components
* Keil uVision 5
* STM32CubeMX

## Architecture



![Draft 1](https://user-images.githubusercontent.com/63955745/207660532-597328c0-d8b3-4280-ae33-cf4e49d51589.png)

## Software Diagram

![Blank diagram (1)](https://user-images.githubusercontent.com/64085224/207703218-2cc8f0d9-f636-4033-95d1-559485ec1c6f.png)




## Demo 1
In this stage, we were able to build the system that simulates the traffic lights system, it includes: 
- 4 motion sensors
- 4 LEDs
- 1 LDR

Circuit: 
This circuit represents four streetlights and each light is turned on when the sensor beforehand detects a car. Here's a photo of the circuit before implementing the 3D model:

![IMG_5283](https://user-images.githubusercontent.com/64085224/204639024-18f7cc54-544a-44ee-8f9a-4dd61c25d466.jpg)



Link to first demo: 
https://drive.google.com/drive/folders/1Ns9d52jxVbqeJSwAlhIhqGWH6Cog8akU?usp=share_link

## Final Demo 
Link to final demo: 
https://drive.google.com/drive/folders/1Wbmjvp6gZyYPXSM3AmdcUler0MQhyzEb?usp=share_link

### 3D model
- We created a 3D model by printing components 

![WhatsApp Image 2022-12-14 at 1 56 04 PM](https://user-images.githubusercontent.com/63955745/207661616-a3f4d9a1-1c9e-44da-8ebe-e721031111d8.jpeg)

### PWM
- Added Pulse-width modulation in order to account for when there is traffic, intensity of light decreases. 


## Future Work
- Connecting the street lights to a system where it can send if the lamp is non functional.
- Having a GPS module in the street light to indicate the location of the led which is nonfunctional.
- Create a real-time dashboard to monitor the power consumption. 

## Limitations
- Time Constraints
- 3D printing


## Slides
https://docs.google.com/presentation/d/1l5NdP5DFU06x7QDu1hoCeR2B9wgZJhgyV4Wb0zbL5t4/edit?usp=sharing

## References 
* https://physics.stackexchange.com/questions/406350/what-is-the-formula-for-the-intensity-of-light-and-how-are-amplitude-frequency
* https://docs.sunfounder.com/projects/sensorkit-v2-arduino/en/latest/lesson_31.html
* https://components101.com/resistors/ldr-datasheet
* https://www.st.com/en/evaluation-tools/nucleo-l432kc.html
* 


