---
icon: lucide/timer
---

# Troubleshooting Time Issues


## The importance of time...
Linux checks timestamps to verify if a certificate for installing a package is correct. Without the correct time, installing packages **does not work**.

ROS2 also uses timestamps to keep track of when a node has sent or received a message. If time issues are off, you will get warnings.

## Fixing time issues

Check the [RTC battery charging.](../hardware/raspberry_pi/rtc_battery.md)