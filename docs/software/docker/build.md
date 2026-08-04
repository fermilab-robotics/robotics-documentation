---
icon: lucide/wrench
---

# Building

## Building the Docker File

Ensure the Pi is connected to the internet before building the Docker image (either by temporarily connecting to through mobile USB tethering, mobile access point, or other means)

```bash
# Build the docker image and launch the container
docker compose build <image_name>
docker compose up <image_name> -d
# Now, enter the environment and execute commands:
docker compose exec <image_name> bash
```

Replace `<image_name>` with the name of your docker image. (e.g. controller_dev, robot_dev, or laptop_dev)

!!! note
    If you get permission issues, ensure you've added your user to the docker group and given it [necessary permissions](../../software/docker/installation.md#docker-permissions).
!!! note
    -d means the Docker file will launch in Detached mode

!!! note
    The build step may take a while for the robot as the sensor libraries and drivers are quite large.

You should now see something like this:
```bash
ros@hermes:~/ws$ 
```

Now, you're ready to [startup the ROS framework!](../docker/build.md)