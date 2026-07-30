# Cloning the Github Repo
!!! warning

    Ensure the computer or Pi has internet access before cloning, otherwise it will fail!
    Ensure the date is correct. See [date issues](../troubleshooting/date_issues.md)

Clone the github repository onto the file system:
```bash
git clone https://github.com/fermilab-robotics/HERMES_ros2_docker.git
```

Github will ask for your username and password (PAT).

!!! note
    Github now uses [Personal Access Tokens (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) instead of passwords for login. To avoid having to copy the PAT repeatedly, save your Personal Access Token using Git Credential Manager

## Saving the Personal Access Token (PAT) to avoid repeated logins
