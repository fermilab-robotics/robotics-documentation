---
icon: lucide/square-terminal
---

# SSH issues

- Ensure the device is connected to your hotspot.
- Login to the device directly (using a monitor) and check network details
```bash
hostname -i
```
- Try to `ping` the device's IP address and see if communication is coming across

- Check if the ssh service is running on the Pi:
```bash
sudo systemctl status ssh
```
If the status is inactive (dead), start it using:
```bash
sudo systemctl start ssh
```

- Restart SSH
```bash
sudo systemctl restart ssh
```
- Check if the username is correct. It should match the username in the terminal.