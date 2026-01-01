# Robots are everywhere and everything
So you want to get into robotics? Good, you're choosing a field that's full of opportunities. 

# What is a robot? 

Here's a Wikipedia page on [robots](https://en.wikipedia.org/wiki/Robot), that's if you want the official definition. 

If you ask me, who has a pretty extreme view in robotics; a robot is any programmable device that can interact with the real world. 

This can be something advanced as a [robot dog](https://bostondynamics.com/products/spot/) or something simpler as a cell phone. Not many people would agree on the cell phone being a robot, but let me give you an example. Let's say you have a cell phone that based on outside temperature vibrates to warn you of a heatwave. This is a robot according to my definition, because it can interact with the real world. 

Here's another, less extreme example: an automated fare gate. Based on your ticket, it can admit entrance to the subway or not. Here's an image of a Stockholm subway fare gate:

![Stockholms subway ticket machine](images/sl.png)

> [!IMPORTANT]
> You don't have to agree with my exact definition, but the most crucial lesson is that robots are already among us and a robot is not only an [ABB robot arm](https://www.abb.com/global/en/areas/robotics/products/robots/articulated-robots/medium-robots/irb-4600) stuck in a factory. 

# Components of any robot system
Every robot system can be divided into two main components: hardware and software. But that's where the simple distinctions end. Hardware and the software can be furher divided into infinite subcomponents. Below I have included the most common subcomponents of a robot system with a bias towards my personal opinion.

## Hardware 
Here are the most common hardware components of a robot system:
- [**Motors**](https://www.mabrobotics.pl/ma-actuators) - rotate components fast mainly for locomotion
- [**Servos**](https://hobbyking.com/en_us/radio-servos/servos.html) - incrementally rotate components with more precision
- [**Sensors**](https://en.wikipedia.org/wiki/Robotic_sensors) - measure external (environment) and internal (robot) states. 
- **Actuators** - Interact with the environment. Eg. [Solenoids](https://se.rs-online.com/web/c/automation-control-gear/solenoids/) to eject weights from an Autonomous Underwater Vehicle (AUV). 
- [**Microcontroller**](https://en.wikipedia.org/wiki/Microcontroller) - A low power computer that can run code which makes the above mentioned components do something. Examples are ESP32, Arduino, Teensy. 
- **Compute power** - A high power computer that works as the main brain of the robot. It sends signals to the microcontrollers to make the robot do specfic tasks. Examples of these tasks are to move a servo 20 degrees, snap a photo, run an object detection algorithm, etc. Examples of compute power are [Raspberry Pi](https://www.raspberrypi.com/), [NVIDIA Jetson](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/), Intel NUC, [cloud compute](https://aws.amazon.com/what-is-cloud-computing/). 
- **Localisation** - Us humans take for granted that we know where we are. A robot needs special hardware (and algortihms - we'll get to that later) to know where it is. Examples are GPS, [IMU](https://en.wikipedia.org/wiki/Inertial_measurement_unit), [wheel encoders](https://docs.idew.org/code-robotics/references/physical-inputs/wheel-encoders), etc. 
- **Physical communication** - Wired connections to exchange data between components (as mentioned above) inside the robot. Examples are USB, Serial, CAN-bus, SPI, I2C, Ethernet. 
- **Wireless communication** - Very few robots work 100% as an isolated system. This means that data that the robot collects needs to be shared with other robots/computers. Short range examples are WiFi and Bluetooth. Long range and low bandwidth examples are LoRa, Sigfox and LTE-M. Long range and high bandwidth examples are 4G, 5G and Starlink. 
- [**Power supply**](https://hobbyking.com/en_us/batteries-chargers.html) - A mobile robot normally relies on a battery solution to power all the above mentioned components. 


## Software

### Low level control - dumb robot

### Autonomous operations - make the dumb robot smart 

### Backend piping - Ensure the data flows as expected

# Future of robotics