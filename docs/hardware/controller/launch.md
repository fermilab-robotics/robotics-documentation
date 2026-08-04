---
icon: lucide/rocket
---

# Launch

Launching the controller software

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
