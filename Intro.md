
# What is a robot? 

Here's a Wikipedia page on [robots](https://en.wikipedia.org/wiki/Robot), that's if you want the official definition. 

> [!IMPORTANT]
> If you ask me, who has a pretty extreme view in robotics; **Definition:** a robot is any programmable device that can interact with the real world. 

This can be something as advanced as a [robot dog](https://bostondynamics.com/products/spot/) or something as simple as a cell phone. Not many people would agree on the cell phone being a robot, but let me give you an example. Let's say you have a cell phone that based on outside temperature vibrates to warn you of a heatwave. This is a robot according to my definition, because it can interact with the real world. 

Here's another, less extreme example: an automated fare gate. Based on your ticket, it can admit entrance to the subway or not. Here's an image of a Stockholm subway fare gate:

![Stockholms subway ticket machine](images/sl.png)

> [!IMPORTANT]
> You don't have to agree with my exact definition, but the most crucial lesson is that robots are already among us and a robot is not only an [ABB robot arm](https://www.abb.com/global/en/areas/robotics/products/robots/articulated-robots/medium-robots/irb-4600) stuck in a factory. 

# Components of any robot system
Every robot system can be divided into two main components: hardware and software. But that's where the simple distinctions end. Hardware and the software can be further divided into infinite subcomponents. Below I have included the most common subcomponents of a robot system with a bias towards my personal opinion.

## Hardware 
Here are the most common hardware components of a robot system:
- [**Motors**](https://www.mabrobotics.pl/ma-actuators) - rotate components fast mainly for locomotion
- [**Servos**](https://hobbyking.com/en_us/radio-servos/servos.html) - incrementally rotate components with more precision
- [**Sensors**](https://en.wikipedia.org/wiki/Robotic_sensors) - measure external (environment) and internal (robot) states. 
- **Actuators** - Interact with the environment. Eg. [Solenoids](https://se.rs-online.com/web/c/automation-control-gear/solenoids/) to eject weights from an Autonomous Underwater Vehicle (AUV). 
- [**Microcontroller**](https://en.wikipedia.org/wiki/Microcontroller) - A low power computer that can run code which makes the above mentioned components do something. Examples are ESP32, Arduino, Teensy. 
- **Compute power** - A high power computer that works as the main brain of the robot. It sends signals to the microcontrollers to make the robot do specific tasks. Examples of these tasks are to move a servo 20 degrees, snap a photo, run an object detection algorithm, etc. Examples of compute power are [Raspberry Pi](https://www.raspberrypi.com/), [NVIDIA Jetson](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/), Intel NUC, [cloud compute](https://aws.amazon.com/what-is-cloud-computing/). 
- **Localisation** - We humans take for granted that we know where we are. A robot needs special hardware (and algorithms - we'll get to that later) to know where it is. Examples are GPS, [IMU](https://en.wikipedia.org/wiki/Inertial_measurement_unit), [wheel encoders](https://docs.idew.org/code-robotics/references/physical-inputs/wheel-encoders), etc. 
- **Physical communication** - Wired connections to exchange data between components (as mentioned above) inside the robot. Examples are USB, Serial, CAN-bus, SPI, I2C, Ethernet. 
- **Wireless communication** - Very few robots work 100% as an isolated system. This means that data that the robot collects needs to be shared with other robots/computers. Short range examples are WiFi and Bluetooth. Long range and low bandwidth examples are LoRa, Sigfox and LTE-M. Long range and high bandwidth examples are 4G, 5G and Starlink. 
- [**Power supply**](https://hobbyking.com/en_us/batteries-chargers.html) - A mobile robot normally relies on a battery solution to power all the above mentioned components. 


## Software
The software stack is what makes the hardware components above do something more than being piles of distilled metal and plastic. 

### Low level control - dumb robot
Here [Control Theory](https://en.wikipedia.org/wiki/Control_theory) and Electronics come into play. 

#### Embedded Systems
This is the main code running on the microcontrollers mentioned above. It's typically written in C/C++ and handles the lowest level of control. It's the code that sends a certain PWM signal to a servo or a motor to make it rotate to a certain angle or speed. 

This code can be written on the bare metal of the microcontroller or on top of an RTOS like [Zephyr](https://www.zephyrproject.org/) or [FreeRTOS](https://www.freertos.org/). 

#### Simple behaviours 
By using control algorithms like eg. [PID controllers](https://en.wikipedia.org/wiki/Proportional%E2%80%93integral%E2%80%93derivative_controller) together with the embedded systems components we can make the robot perform "simple" tasks like moving to a certain GPS coordinate, follow a line or pick up an object. 

This is typically written in higher level languages like Python or C++ and runs on the compute power component mentioned above. A widely used framework to structure this type of code is [Robot Operating System (ROS)](https://www.ros.org/). 


### Autonomous operations - make the dumb robot smart 
When you have the low level control in place, you can start to make the robot perform "smart" tasks by combining the low level controls mentioned above. By using [State Machines](https://en.wikipedia.org/wiki/Finite-state_machine) and [Behaviour Trees](https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control)). 

Here's an example of a state machine for a fruit picking robot:
```
Apple detected --> Determine that apple is within reach --> Raise arm to apple's position --> Close gripper --> Move arm to storage position --> Open gripper --> Verify that apple is inside storage location 
```
It's also here that AI functionalities would be added, but notice that there's so much more to a robot than just AI. That's just the cherry on top...

### Backend piping - Ensure the data flows as expected
How do you make sure that the data flows as expected? If this is not in place, your robot will not be more than a demo stunt. 

Examples on the embedded level are RTOSes mentioned above. For the autonomous operations a common solution is to use ROS, in my opinion it can sometimes be bloatware. There are well functioning solutions in the web world like [Kubernetes](https://kubernetes.io/), [Docker](https://www.docker.com/) and [Golang](https://golang.org/). 


# Future of robotics
Robotics is in a paradigm shift. Thanks to recent advances in generative AI, computers can now understand complex scenarios that were previously only possible for humans. However, this is far away from the only bottleneck of robotics. There are very few robot bodies that work well in the real world. But thanks to the advances in robot hardware, robust and durable "Volvos of robotics" are entering the market. 