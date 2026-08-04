---
icon: lucide/rocket
---

# Launch

Launching command:

```bash
ros2 launch hermes_description hermes.launch.py
```

!!! note
    Ensure the Pico is [flashed](../raspberry_pi_pico/flash.md) and plugged into the Laptop via the micro-USB to USB cable before launching

If you get an Bad File Descriptor error, it is likely a [serial communications issue](../../troubleshooting/serial_comms.md) between the Pi and the Pico.

