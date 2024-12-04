# Traffic Light Detection System

##  Overview
This project aims to develop a Traffic Light Detection System using two Raspberry Pi 4B devices, a camera module, and machine learning techniques. The server Pi, will capture video frames and send them to the client Pi over a socket connection. The client Pi will identify traffic lights and classify their color (red, yellow, or green). Based on the classification, the corresponding color LED will be lit up. This system can be beneficial for autonomous driving applications, traffic monitoring, and urban planning.

The client Pi will use OpenCV for detecting traffic lights and TensorFlow Lite for color classification, with the help of a pretrained EfficientNet Lite model. 

### Block Diagram
![block_diagram](https://github.com/user-attachments/assets/37b67c12-49b6-4f2b-b4f6-cc810aebad2d)

## Project Goals
* Real-time Traffic Light Detection: Detect traffic lights from video frames captured by the server Pi.
* Traffic Light Color Classification: Classify the detected traffic lights' colors (red, yellow, green) on the client Pi using machine learning.
* Communication Between Pis: Establish socket communication for transferring video frames from the server Pi to the client Pi.
* LED Indicator System: Light up LEDs on the client Pi corresponding to the detected traffic light color.

## Target Build System
* Server Pi: Will use a custom Buildroot Linux image
* Client Pi: Will use a standard Linux image.

## Hardware Platform
This project will use the Raspberry Pi 4B as the primary hardware platform.

### Hardware Components
* USB Camera: Logitech C270
* LEDs: To indicate the detected traffic light color (red, yellow, green)

## Open Source Projects Used
* [OpenCV](https://github.com/opencv/opencv)
* [TensorFlow Lite](https://www.tensorflow.org/lite)
* [Buildroot](https://github.com/buildroot/buildroot)

## Previously Discussed Content
* Buildroot
* Socket Communication

I will be using content from previous assignments - for building the custom image as well as for my socket communication between the server and the client. Specifics will be added as I progress in the project.

## New Content
* Buildroot: Building a custom Linux image using Buildroot for Raspberry Pi
* TensorFlow Lite: Use TensorFlow Lite for real-time traffic light color classification.
* OpenCV: Implement OpenCV for detecting traffic lights in video frames.
* Integrating LEDs: Use LEDs to display the detected traffic light color.

## Shared Material
This project is similar to a class project I did in a previous semester (ECEN 5623), where one board captured a camera feed and sent it to another board over a network using UDP sockets. The focus of that project was to handle video smoothly on a single CPU, with careful scheduling to keep the feed steady.

The idea is similar, but this Traffic Light Detection System takes it a step further by adding real-time processing and traffic light color detection using machine learning. I anticipate depending more on my previous socket assignments for the common parts between both projects but will add if I use any additional material from that work.

For the traffic light detection using OpenCV, I used code from ECEN5623 (simple-hough-eliptical-interactive authored by Sam Siewert) as starter code.

## Source Code Organization
Buildroot Repository and Application code will be hosted at [GitHub - final-project-traptibalgi](https://github.com/cu-ecen-aeld/final-project-traptibalgi)

## Team project members:
Trapti Damodar Balgi

## Schedule Page
[Project Schedule](https://github.com/users/traptibalgi/projects/1/views/1)

## References Used for Setup and Starter Code
1. https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot
2. https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/V4L2-Drivers-for-Camera-interfacing
3. https://github.com/siewertsmooc/RTES-ECEE-5623/blob/main/simple-capture/capture.c#L92







































