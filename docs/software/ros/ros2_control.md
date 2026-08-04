# ROS2 Control

ROS2 Control is a library for controlling.


## Hardware Interface
Speaks to the hardware and exposes it.

For a Differential Drive robot, the Hardware Interfaces may look like:

- Command Interfaces (how to control the robot)
    - e.g. Velocity
- State Interface
    - Position
    - Velocity

We could add additional hardware interfaces for a robotic arm, etc.

## Controller Manager
Communicates with Hardware Interfaces through Resource Managers. Loads `xacro` files

## Sources
[Articulated Robotics Video](https://www.youtube.com/watch?v=4QKsDf1c4hc)