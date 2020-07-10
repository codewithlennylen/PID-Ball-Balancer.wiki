
## Introduction
This is a simple 1-Axis Ball Balancer. A spherical Object (preferably a ping-pong ball) is placed on a beam attached to a servo on one end and an ultrasonic sensor on the other end. The objective is to always make sure the ball is at the center of the beam.
_The original inspiration for this project came from Electronoobs YouTube Channel, especially the series about PID Controllers._

**This project is meant to take you through my journey as I learn about PID Controllers and implement them in a project.** I will try to document every single step right from research stage to my thought-process and eventually optimizing the project. (making it run more efficiently)

Before getting into all the complex controls and stuff, the first thing I did-after building the mechanical contraption-was write software that checks the overall function of all the included sensors and actuators
Simply put it, I wrote an Arduino program that reads the Ultrasonic Sensor to check that it is working as it should; the program also moves the servo up and down between 30 and 130 degrees to ensure the arm/lever/beam was moving up and down freely and thus allowing the ping-pong ball to roll along the lever freely.
**Code :** _Demo_Code/Basic_Test/Basic_Test.ino_