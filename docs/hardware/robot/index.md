---
icon: lucide/bot
---

# Robot Setup
This guide covers setting up the robot's software.

### Prerequisites
A laptop with the following programs installed:

- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- Single-board computer: A Raspberry Pi with at least 4GB of RAM (e.g. Pi 4 or Pi 5)
- MicroSD card (or NVMe drive) with at least 32GB
- [VSCode](https://code.visualstudio.com/)

!!! note

    In principle, an Nvidia Jetson Nano/Orin could run the robotic framework if the appropriate Docker stage was [created](./software/docker/stages#adding-a-new-docker-stage); however this has not been tested.

## Setup Steps

1. [Install Raspberry Pi OS on the robot](../raspberry_pi/raspberry_pi_os.md)
2. [Clone the Github repository onto the robot](../../getting-started/cloning_the_repo.md)
3. [Install Docker onto the robot](../../software/docker/installation.md)

!!! notebuild.md
If using a Raspberry Pi for the robot, ensure it has been [properly configured]
Now, proceed to [startup](./startup.md) to build the Docker File and launch the ROS2 framework!