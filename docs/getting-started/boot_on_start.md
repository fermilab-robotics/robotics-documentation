# Booting on Start

1. Enable Docker as a `systemmd` service:
```bash
sudo systemctl enable docker
```

## The Docker Compose file

Here is the [configuration](https://docs.docker.com/engine/containers/start-containers-automatically/#use-a-restart-policy) for auto restarting.

It has been configured in the docker compose file to auto-restart `unless-stopped`.


## Configure Docker to run the ROS2 launch file

the RUN command determines what launch file is auto-configured to start.

## Enable Hotspot at Boot in Linux

Run:
```bash
sudo nmcli conn modify Hotspot connection.autoconnect true
```
