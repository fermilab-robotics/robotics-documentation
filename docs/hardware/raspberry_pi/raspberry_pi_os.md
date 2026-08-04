# Installing Raspberry Pi OS

### Prerequisites
A laptop with the following programs installed:

- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- Single-board computer: A Raspberry Pi with at least 4GB of RAM (e.g. Pi 4 or Pi 5)
- MicroSD card (or NVMe drive) with at least 32GB
- [VSCode](https://code.visualstudio.com/)

!!! note

    In principle, an Nvidia Jetson Nano/Orin could run the robotic framework if the appropriate Docker stage was created; however this has not been tested.


!!! note
    Raspberry Pi OS Lite (64-bit) is recommended for performance, though this lacks a desktop environment. 
    For easy debugging, install the full Raspberry Pi OS.
    While Ubuntu Desktop/Server could work as the base OS, it has not been reliably tested with this framework and would require heavy reconfiguration.

Use [**Raspberry Pi Imager**](https://www.raspberrypi.com/software/) to flash Raspberry Pi OS onto SD Card.

### OS Customization Settings

#### General
- Set hostname (e.g. `hermes` for robot, `controller` for controller)
- Set username and password
- Configure wireless LAN to connect to access point (e.g. `fermi-robotics`)
- Locale Settings: Set to America/Chicago

#### Services
- Enable SSH and use password authentication


Boot into the OS on the Pi (by connecting to an external monitor and keyboard)

!!! note

    The official 27W adapter is recommended for the Pi 5. However, in testing, Pi 4 adapters work fine too, though power to certain ports may be limited.