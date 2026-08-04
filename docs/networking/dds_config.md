---
icon: lucide/chevrons-left-right-ellipsis
---

# DDS configuration
CycloneDDS was used for communication between the Robot and the Controller.

Network configuration settings are located in `./cyclonedds.xml`.

## One XML Config File or Many?
It was decided to use one `cyclonedds.xml` file at the root, as opposed to multiple for each device.

## Multicast vs. Unicast
It was decided to use multicast, because the network is isolated from the Fermilab Network as of now, and Multicast is more flexible with different IP addresses.

## Static IP's vs. Dynamic DHCP
It was decided to use Dynamic IP addresses, in the future static Ip's could be used for stability