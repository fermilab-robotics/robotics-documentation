---
icon: lucide/rocket
---

# Launch

Launching the Pico Read Software:

```bash
ros2 launch hermes_description hermes.launch.py
```

To test that the Pico Driver is receiving commands, plug in the joystick and run in another terminal:
```bash
ros2 launch my_bringup joystick.launch.py 
```

and move around the joystick, observing the LED's / Motor Movement.


!!! note
    Ensure the Pico is [flashed](../raspberry_pi_pico/flash.md) and plugged into the Laptop via the micro-USB to USB cable before launching


If you get an Bad File Descriptor error, it is likely a [serial communications issue.](../../troubleshooting/serial_comms.md)

Launching the robot as a whole:

Now run the launch script:
`ros2 launch my_bringup server.launch.py`

To launch camera:
`ros2 run realsense2_camera realsense2_camera_node`