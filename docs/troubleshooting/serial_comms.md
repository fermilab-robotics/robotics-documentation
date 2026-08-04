---
icon: lucide/usb
---


# Troubleshooting Serial Communication Issues

Serial communications issues in Linux typically boil down to permission and configuration problems.

## Outside Docker Container

### Diagnosis
Check if Linux can detect your hardware edvice:
```bash
lsusb
```
If you see your device but can't access it, it's probably a permissions issue.

To list serial devices, 
```bash
ls /dev/tty*
```

(Look for /dev/ttyACM0 or /dev/ttyACM1, typical names for Pico)

### Fixing Permissions
By default, Linux requires the `user` to be added to the `dialout` group before they can access the serial port.

```bash
sudo usermod -a -G dialout $USER
```

Now, *log out and log back in* for the changes to take effect.

### The `screen` tool

To diagnose issues, it's useful to use the `screen` utility in Linux.
Install Screen:
```bash
sudo apt update && sudo apt install screen
```

To open up the screen terminal,
```bash
screen /dev/ttyACM0 115200
```

If that doesn't work, try it with `sudo`. If `sudo` works, it's definitely a permissions issue.

## Inside Docker Container

The dialout group should be added inside the user container in the Docker File line. 
It's likely a "device busy" issue. 
**Have you tried plugging it out and in again**?


If not, check the Devices in Docker video for more info.


## Configuration Issues

### Changed Device Name
Depending on the Pi's/Laptop's mood, it may assign the Pico to `/dev/ttyACM0` OR `/dev/ttyACM1`.
Setting up a fixed name should be possible by creating a `udev` rule, but that is not implemented yet.
Try to get it to attach to `/dev/ttyACM0`.

### Flow Control Check
LibSerial's default on the Pi may leave FlowControl off. Fixed in code

## Sources
1. [Devices in Docker: Serial Communication](https://youtu.be/uf4zOigzTFo?si=0fJaqTf6Ja3O-9CO&t=654)