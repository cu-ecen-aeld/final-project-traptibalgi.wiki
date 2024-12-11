# Overview - Traffic Light Detection System
This project focuses on developing a Traffic Light Detection System using the following key components:

* Two Raspberry Pi 4B devices
* A USB camera
* OpenCV for image processing

![Block Diagram](https://github.com/user-attachments/assets/6327a555-b739-48c1-a7e9-ffc116f2d2a7)


## System Architecture:

### Server Raspberry Pi:
* Captures video frames using a USB camera.
* Transmits frames to the client Raspberry Pi via a socket connection using UDP.

### Client Raspberry Pi:
* Processes the received frames using OpenCV.
* Detects traffic lights and classifies their colors (red, yellow, or green).
* Lights up corresponding LEDs to indicate the result.

# Video Outline

Link - [Demo](https://1drv.ms/v/c/df4747453232d3e3/ETdgS3rsHIlCoIIFUZuMONcB4yjOsvAc8-8A6Q7-r_NiWg)

This Video Demonstrates:

* A quick overview of the project.
* The setup process for implementing the system.
* A live demo showing how the system works.

# Challenges

1. Real-Time Processing with Improved Performance:
Initially, I transferred frames over TCP without encoding or decoding, resulting in slow performance—around 5-6 FPS on a moderately slow network. By switching to UDP and incorporating JPEG encoding/decoding, performance improved significantly, reaching approximately 20 FPS on the same network.

2. Traffic Light Detection with OpenCV:
OpenCV was effective, but the traffic light detection occasionally produced false positives. Integrating TensorFlow Lite and leveraging its models could enhance accuracy. However, achieving good performance with TensorFlow Lite might require an additional hardware accelerator.

# Lessons Learned:

1. Building custom images tailored to specific hardware.
2. Capturing video using V4L2 and understanding its workflow.
3. Utilizing OpenCV for image processing and exploring its capabilities.