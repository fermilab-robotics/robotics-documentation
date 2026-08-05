---
icon: lucide/timer
---

# Troubleshooting Time Issues


## The importance of time...
Linux checks timestamps to verify if a certificate for installing a package is correct. Without the correct time, installing packages **does not work**.

ROS2 also uses timestamps to keep track of when a node has sent or received a message. If time issues are off, you will get warnings.

## Fixing time issues

### Using `chrony` to sync time:

Chrony can help sync up the robot and controller with the laptop time (or the laptop to the controller's time)

Install chrony:
```bash
sudo apt update && sudo apt install chrony -y
```

Now, sync up the time with the laptop/host server
```bash
sudo nano /etc/chrony/chrony.conf
# Add these lines
allow 10.42.0.0/24 (or whatever the IP subnet is)
local stratum 10
```

and replace pool line with:
```bash
server 10.42.0.1  iburst
```

Apply the new settings:
```bash
sudo systemctl restart chrony
sudo systemctl enable chrony
```

## Adding an RTC clock

Check the [RTC battery charging.](../hardware/raspberry_pi/rtc_battery.md)