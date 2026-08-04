# ROS Node Launch Issue
```mermaid
flowchart TD
    start([Start]) --> ros_node_launch_issue{ROS Node Lanuch Issue Issue}

    ros_node_launch_issue --> is_sourced{Has the overlay been sourced?}

    is_sourced -->|Yes| is_hardware_node{Is it a hardware node}
    is_sourced -->|No| source_overlay{source install/setup.bash}

    is_hardware_node --> |Yes| check_hardware([Go to Hardware Issues])


```