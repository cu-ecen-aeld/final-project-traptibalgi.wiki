# Traffic Light Detection System

##  Overview
This project aims to develop a Traffic Light Detection System using two Raspberry Pi 4B devices, a USB camera, and OpenCV. The system consists of a server Raspberry Pi and a client Raspberry Pi:

1. The server Pi captures video frames from a USB camera and transmits them to the client over a socket connection.
1. The client Pi processes the received video frames using OpenCV to detect traffic lights and classify their colors (red, yellow, or green). Based on the classification, an LED corresponding to the detected color will light up. The client Pi will use OpenCV for detecting traffic lights and color classification. 

### Block Diagram
![Block Diagram](https://github.com/user-attachments/assets/399fc6e8-f768-4c3e-8f78-ec91ba662dcd)

## Project Goals
* Communication Between Pis: Establish a socket communication for transferring video frames from the server Pi to the client Pi.
* Real-time Traffic Light Detection: Detect traffic lights from video frames captured by the server Pi.
* Traffic Light Color Classification: Use OpenCV on the client Pi to classify the detected traffic lights' colors (red, yellow, green).
* LED Indicator System: Light up LEDs on the client Pi corresponding to the classified traffic light color.

## Target Build System
* Server Pi: Runs on a custom Linux image built using Buildroot.
* Client Pi: Operates on a standard Linux image.

## Hardware Platform
This project uses the Raspberry Pi 4B as the primary hardware platform for both the server and client.

### Hardware Components
* USB Camera: Logitech C270 for video capture.
* LEDs: Red, yellow, and green LEDs to display the detected traffic light color.

## Open Source Projects Used
* [OpenCV](https://github.com/opencv/opencv) - For image processing i.e traffic light detection and color classification.
* [Buildroot](https://github.com/buildroot/buildroot) - For creating a custom Linux image for the server Pi.

## Previously Discussed Content
* Buildroot - Knowledge from previous assignments on building custom Linux images for embedded devices.
* Socket Communication - Techniques from pevious assignments to establish a socket communication over a network for data transfer.

## New Content
* Buildroot: Building a custom Linux image using Buildroot for the server Pi
* Socket Communication: Using the UDP protocol for frame transfer, more suitable for real-time streaming applications.
* Server-Side Compression: Perform image compression on the server before transferring frames to reduce latency.
* OpenCV: Implementing traffic light detection and color classification.
* Integrating LEDs: Use LEDs to display the classified traffic light color.

## Shared Material
This project is similar to a class project I did in a previous semester (ECEN 5623), where one board captured camera feed and sent it to another board over a network using UDP sockets. The focus of that project was to handle video smoothly on a single CPU, with careful scheduling to keep the feed steady.

The idea is similar, but this Traffic Light Detection System takes it a step further by adding real-time processing and traffic light color detection using OpenCV. I did not end up using any content from this project.

## Source Code Organization
Buildroot Repository and Application code will both be hosted at [GitHub - final-project-traptibalgi](https://github.com/cu-ecen-aeld/final-project-traptibalgi)

## Team project members:
Trapti Damodar Balgi

## Schedule Page
[Project Schedule](https://github.com/users/traptibalgi/projects/1/views/1)

## Demo Video
[DEMO VIDEO](https://github.com/cu-ecen-aeld/final-project-traptibalgi/wiki/Trapti's-Final-Project-Video)







































