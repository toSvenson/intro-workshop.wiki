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
1. [Account Setup](Account-Setup)
 1. Create Particle.io account
 2. Create Microsoft Azure account
 3. Create IFTTT account
 4. Create Google Developer account
1. [Laptop Setup](Laptop-Setup)
 1. [Node.js](Laptop-Setup#node.js)
 2. [Particle-cli](Laptop-Setup#particle-cli)
2. [Build a Temperature Sensor](Photon-Temperature-Sensor)
	1. [Wire up the circuit on breadboard](Photon-Temperature-Sensor#wire-up-the-circuit-on-breadboard)
	2. [Connect Photon to the cloud](Photon-Temperature-Sensor#connect-photon-to-the-cloud)
	3. [Write sketch and program the Photon](Photon-Temperature-Sensor#write-sketch-for-the-photon)
3. Build a Light Sensor
4. Build an "Internet Button"
5. Push data of the sensors to Microsoft Azure
  1. Setup Microsoft Azure Event Hub
  2. Push Temperature Sensor data to Event Hub
  3. Push Light Sensor data to Event Hub
