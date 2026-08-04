---
icon: lucide/chevrons-left-right-ellipsis
---

# Network Issues

## Strategy for Isolating Network issues
```mermaid
flowchart TD
    start([Start]) --> network_issue{Network Issue}

    network_issue --> check_ros_domain_id{Can the device loopback and contact itself}

    check_linux_hardware --> |Yes| check_docker_hardware{Can Docker see the hardware?}
    check_linux_hardware --> |No| is_port{Is it a port}

    is_port --> |Yes| yes_is_port{Check dialout group}
    is_port --> |No| no_not_port{Is it a sensor?}
    
```

## Common DDS issues


