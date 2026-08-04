# Installing Raspberry Pi OS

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