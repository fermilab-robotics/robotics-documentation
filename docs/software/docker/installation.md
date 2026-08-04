# Installing Docker

To install Docker, follow the [official installation guide](https://docs.docker.com/engine/install).

!!! note
    - For Raspberry Pi OS, select the Debian `arm64` platform
    - For Ubuntu, select the Ubuntu platform

Use the [convenience script](https://docs.docker.com/engine/install/debian/#install-using-the-convenience-script) for quickstart: 
```bash
 curl -fsSL https://get.docker.com -o get-docker.sh
 sudo sh get-docker.sh
```

## Docker Permissions
To run Docker without `sudo`:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

[See more on permissions from the Docker Docs.](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)

