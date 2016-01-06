# IoT Introduction Workshop

During this hands-on workshop you will get to know the basics to create an IoT application using sensors, microprocessors and Microsoft Azure services.

The experience of creating a complete IoT chain from scratch gives you valuable insights and deeper understanding.

## Overview

You are going to build some IoT sensors producing different kinds of data. These sensors can run autonomously (battery- or adapter-powered) and connect to the internet using a Wi-Fi connection. TODO: extend

## In this workshop, you will

- learn about different types of development boards, sensors, etc.
- build a simple sensor by wiring up a circuit and program the microcontroller
- build an "Internet Button"
- stream data to the cloud service
- build a real-time dashboard to visualize all the data


Get started: [Introduction to the IoT Gear >>](IoT-Gear)


## Table of Contents

1. [IoT Gear](IoT-Gear)
 1. [Microprocessors](IoT-Gear#overview-of-microprocessors)
 2. Sensors
2. [Account Setup](Account-Setup)
 1. Create Particle.io account
 2. Create Microsoft Azure account
 3. Create IFTTT account
 4. Create Google Developer account
3. [Laptop Setup](Laptop-Setup)
 1. [Node.js](Laptop-Setup#node.js)
 2. [Particle-cli](Laptop-Setup#particle-cli)
4. [Build a Temperature Sensor](Photon-Temperature-Sensor)
	1. [Wire up the circuit on breadboard](Photon-Temperature-Sensor#wire-up-the-circuit-on-breadboard)
	2. [Connect Photon to the cloud](Photon-Temperature-Sensor#connect-photon-to-the-cloud)
	3. [Write sketch and program the Photon](Photon-Temperature-Sensor#write-sketch-for-the-photon)
5. [Build a Distance Sensor](Photon-Distance-Sensor)
6. [Build a Servomotor Actuator](Photon-Servo-Actuator)
7. [Control Servo with Distance Sensor](Photon-Servo-And-Distance)
8. Build an "Internet Button"
9. [Create IFTTT Recipies](Photon-To-IFTTT)
10. Push data of the sensors to Microsoft Azure (Future)
  1. Setup Microsoft Azure Event Hub
  2. Push Temperature Sensor data to Event Hub
  3. Push Light Sensor data to Event Hub
