
# Hardware Issues
```mermaid
flowchart TD
    start([Start]) --> hardware_issue{Hardware Issue}

    hardware_issue --> check_linux_hardware{Can Linux see the hardware?}

    check_linux_hardware --> |Yes| check_docker_hardware{Can Docker see the hardware?}
    check_linux_hardware --> |No| is_port{Is it a port}

    is_port --> |Yes| yes_is_port{Check dialout group}
    is_port --> |No| no_not_port{Is it a sensor?}
    
```

## Motor issues
Motor's aren't turning? check for integer truncation in pico
## Gamepad issues


## Serial Issues

Linux requires...

## Port issues
The Pi can give the pico a different name. To fix this, (create a `udev` rule on the Pi for the Pico)

## Sources:
- [Devices in Docker](https://www.youtube.com/watch?v=uf4zOigzTFo)
