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
Now, configure the [development laptop](../hardware/laptop/index.md) as the hotspot. This is most easily done through the Ubuntu GUI on the ThinkPad. 
Go to Settings/Wi-Fi/Turn On Wi-Fi Hotspot.. and create a hotspot

!!! warning

    There may be high latency in the controller's camera feed if setting up the Laptop as the Wi-Fi hotspot.


## Production Setup

In production and deployment, our controller will be the main hotspot, with the laptop connecting to it as needed for visualization.


![Production Wireless Interface Network](../images/Wireless_Interface_Map_Prod.svg)


