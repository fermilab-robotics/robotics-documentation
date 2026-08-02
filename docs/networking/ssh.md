---
icon: lucide/square-terminal
---

# SSH guide


You may now SSH into the Pi:

`ssh [username]@[ip address]`

Connection Refused?

- Check if the ssh service is running on the Pi:
```bash
sudo systemctl status ssh
```
If the status is inactive (dead), start it using:
```bash
sudo systemctl start ssh
```
- Check if the username is correct. It should match the username in the terminal.

Use the [VSCode Remote SSH extension](https://code.visualstudio.com/docs/remote/ssh) for convenience:

![VSCode SSH Tool](../images/VSCode_SSH.png)


!!! note

    Create an SSH key to avoid repeatedly having to log in.

