

# Overview
The aim of this project is to create a custom embedded Linux distribution for Raspberry Pi consisting of a minimum required functionality for the project application. The motivation for the application is to better the existing fingerprint based attendance system by adding another security layer to check the users body temperature. The project application consists of Raspberry Pi as the main processor, MLX90614 which is a non contact body temperature sensor, GT-521F32 which is a fingerprint sensor and a HDMI based computer display to interact with the system.

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-chth2844/blob/main/images/Sprint3_Block_Diagram.png)

## Goals & Motivation
The motivation for the project is to improvise the existing secure attendance systems by adding a layer to check if the persons body temperature is within threshold. This application finds its place in a post-covid pandemic world.

Goals of the Project  
* Create custom embedded linux distributions for the system
* Create a GUI interface foe user to interact with the system
* Interface temperature sensor using I2C protocol as a user space driver
* Interface fingerprint sensor using UART protocol as a user space driver
* Establish reliable SSH communication between client & server

# Target Build System
The target Build System used in this project is Yocto.

# Hardware Platform
We will be using two Raspberry Pi Model 4, one GT-521F32 Fingerprint Sensor, one MLX90614 temperature sensor and a HDMI based computer display

# Open Source Projects Used
[Yocto](https://www.yoctoproject.org)  
[Qt5](https://www.qt.io)  
[Fingerprint Sensor](https://github.com/sparkfun/Fingerprint_Scanner-TTL) 


# Previously Discussed Content
Following content will be utilized from the assignments  
* socket-server implementation 
* yocto based image generation

# New Content
Following new content will be added to the project
* Implementation of Qt5 C++ based framework for GUI development
* Implementation of I2C protocol for sensor interface
* Implementation of GPIO using sysfs interface
* Implementation of UART protocol for sensor interface
* Implementation of Message queues for Inter Process Communication

# Shared Material
N/A

# Source Code Organization


[Client Yocto Build & Sensors Code Repository](https://github.com/cu-ecen-aeld/final-project-shni9045 ).

[server Ycoto Build  Repository](https://github.com/cu-ecen-aeld/final-project-chth2844.git)


# Group Overview

## Team project members:

**Shrikant Nimhan**

* GUI interface for client
* Interfacing Temperature sensor with server board 
* Implementation of GPIO using sysfs interface
* Client socket implementation
* Building Yocto Image for client board
* Sensor Message Queue communication

**Chirayu Thakur**

* Interfacing Fingerprint sensor with server board 
* Server socket implementation
* Building Yocto Image for server board 



# Schedule Page
[Schedule Page](https://github.com/cu-ecen-aeld/final-project-chth2844/wiki/Project-Schedule)

# Student Video Demos Wiki
[Shrikant's Demo Video Wiki Page](https://github.com/cu-ecen-aeld/final-project-chth2844/wiki/Shrikant's-Final-Project-Video)  
[Chirayu's Demo Video Wiki Page](https://github.com/cu-ecen-aeld/final-project-chth2844/wiki/Chirayu's-Final-Project-Video)