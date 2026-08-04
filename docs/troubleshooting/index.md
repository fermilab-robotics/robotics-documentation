---
icon: lucide/wrench
---

# Troubleshooting common problems

## Strategy for Isolating Issues
```mermaid

flowchart TD
    start([Start]) --> error_type{Error}

    error_type --> ssh_check{Are you able to SSH into the device?}
    
    ssh_check --> |No|ssh_issue{Go to SSH Issues}
    ssh_check --> |Yes|docker_check[Is Docker Image building?]

    docker_check -->|Yes| ros_build{Is Colcon Building?}
    docker_check -->|No| pi_net{Is Pi connected to internet?}

    ros_build -->|Yes| ros_check{Is ROS node launching?}
    ros_build -->|No| check_colcon_error{Check Build Error}

    ros_check -->|Yes| ros_comm{Are ROS2 Nodes Communicating?}
    ros_check -->|No| ros_node_launch_issue{Go to ROS Node Issues}
    
    ros_comm -->|No| comms_issue[Go to Network Issues]
    ros_comm -->|Yes| ros_launch[Are ROS2 launch files launching?]

    ros_launch --> |Yes| time_issue{Are the ROS nodes rejecting due to time difference?}
    ros_launch --> |No| check_ros_syntax{Check the error}
    
    pi_net -->|Yes| pi_time[Is Pi Time correct?]
    pi_net -->|No| connect_pi[Connect to internet and retry]
```


## Software Issues
### Linux Permission Issues
- [Pi-Pico communication issues](./serial_comms.md)

### ROS2 Issues
- [ROS2 communication issues]()
- [ROS2 Missing Packages](./)
### Docker Issues
- [Docker file build issues]()
- [Time sync issues](./time_issues.md)
- [Latency issues]()
- [SSH issues]()

## Hardware Issues
- [Camera Feed Low-Quality]()
- [Pi-Pico communication issues](./serial_comms.md)
