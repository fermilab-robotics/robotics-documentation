---
icon: lucide/wifi-cog
---

# Access Points

Setting up the access point configuration is important in order to enable communication between the [robot](../hardware/robot/index.md), [controller](../hardware/controller/index.md), and [development laptop](../hardware/laptop/index.md).

## Installing NetworkManager

By default, Ubuntu uses NetworkManager, or `nmcli`, as the default network tool to configure connections. If using another Linux Distro, or if not already installed, install and enable Network Manager:

```bash
# Install NetworkManager
sudo apt update && sudo apt install network-manager

# Enable network manager
sudo systemctl start NetworkManager
sudo systemctl enable NetworkManager
```

## Development Setup

In development, it's useful to have the [development laptop](../hardware/laptop/index.md) be the main hotspot to enable internet access and easy testing, as shown in the Wireless Interface Network map below.


![Development Wireless Interface Network](../images/Wireless_Interface_Map_Dev.svg)


### Creating Wi-Fi Hotspot on Laptop
Now, configure the [development laptop](../hardware/laptop/index.md) as the hotspot. This is most easily done through the Ubuntu GUI on the ThinkPad:

1. Open Settings
2. Click on Wi-Fi in the left sidebar
3. Click "Turn On Wi-Fi Hotspot..."
4. Enter the desired Network Name (SSID) and Password
5. Click "Turn On"

Alternatively, create a Hotspot [through the command line.](https://unix.stackexchange.com/questions/234552/create-wireless-access-point-and-share-internet-connection-with-nmcli)

!!! warning

    There may be high latency in the controller's camera feed if setting up the Laptop as the Wi-Fi hotspot.


## Production Setup

In production and deployment, the controller will be the main hotspot, with the laptop connecting to it as required for visualization.


![Production Wireless Interface Network](../images/Wireless_Interface_Map_Prod.svg)


To setup production layout, run these commands on the controller:
```bash
sudo nmcli device wifi hotspot ssid "fermi-robotics" password "coolrobots" ifname wlan0
```

Now run `hostname -i` on the robot to find it's IP (by connecting it to a monitor)

!!! note

    If internet connection is required on the robot or controller in production setup, use USB Tethering from a mobile device, ethernet on the Fermilab network (ensure the device is registered on the network BEFORE plugging it in first), or use a network switch. 