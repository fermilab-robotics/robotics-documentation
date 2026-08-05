# RVR Migration Guide

To setup the code on the RVR robot, the components of the framework must be incrementally built out and tested. 

## Update the Pico Motor Driver

- [Update the Pin Configurations on the Pico in the pins.h file](https://github.com/fermilab-robotics/Pico_Motor_Driver)

!!! note
    Test the Pico Motor Driver by connecting the motor direction and pwm outputs to LED's, testing on a breadboard before validating with real motors.


## Update the ROS2 Launch Files
- Create a new launch file in the launch/ folder of `my_bringup`, launching rovers components. Copy off of `hermes.launch.py`, call this `rvr.launch.py`. If not using the `realsense` camera, remove that, and add a ROS library for the Pi Camera.

!!! note
    You may re-use the URDF (robot description file) of HERMES onto RVR, if odometry and SLAM/NAV don't matter yet.