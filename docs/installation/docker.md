# Installing Docker

To install Docker, follow the [official installation guide](https://docs.docker.com/engine/install).

Use the [convenience script](https://docs.docker.com/engine/install/debian/#install-using-the-convenience-script) for quickstart: 
```bash
 curl -fsSL https://get.docker.com -o get-docker.sh
 sudo sh get-docker.sh
```
Give necessary permissions to Docker:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

## Platform
- For Raspberry Pi OS, select the Debian `arm64` platform
- For Ubuntu, select the Ubuntu platform