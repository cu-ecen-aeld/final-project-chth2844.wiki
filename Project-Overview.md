

# Overview
The aim of this project is to create a custom embedded Linux distribution for Raspberry Pi consisting of a minimum required functionality for the project application. The motivation for the application is to better the existing fingerprint based attendance system by adding another security layer to check the users body temperature. The project application consists of Raspberry Pi as the main processor,MLX90614 which is a non contact body temperature sensor, GT-521F32 which is a fingerprint sensor and a graphic LCD for displaying login status and other details to the user.

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-chth2844/blob/main/images/AESD_Pro_imgbd.png)


# Target Build System
The target Build System used in this project is Yocto.

# Hardware Platform
We will be using two Raspberry Pi Model 3B's, one Nokia 5110 LCD display, one GT-521F32 Fingerprint Sensor and one MLX90614 temperature sensor

# Open Source Projects Used
[Fingerprint Sensor](https://github.com/sparkfun/Fingerprint_Scanner-TTL) \
[LCD Display](https://github.com/sparkfun/GraphicLCD_Nokia_5110.git) 

# Previously Discussed Content
Following content will be utilized from the assignments  
* socket-server implementation 
* yocto based image generation

# New Content
Following new content will be added to the project
* Implementation of I2C protocol for sensor interface
* Implementation of SPI protocol for sensor interface
* Implementation of UART protocol for sensor interface
* Implementation of Message queues for Inter Process Communication

# Shared Material
N/A

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview

## Team project members:

**Shrikant Nimhan**

* Interfacing Temperature sensor with server board 
* Interfacing LCD Display with client board 
* Building Yocto Image for server board

**Chirayu Thakur**

* Interfacing Fingerprint sensor with server board 
* Building Yocto Image for client board 
* Implementing Message Queue for inter process communication

# Schedule Page
[Schedule Page](https://github.com/cu-ecen-aeld/final-project-chth2844/wiki/Project-Schedule)