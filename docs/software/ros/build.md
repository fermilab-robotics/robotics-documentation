---
icon: lucide/wrench
---

## Building the ROS2 Packages
```bash
# Build the ROS2 packages
colcon build
```

This should only take a few seconds.


Now, source the installed packages so ROS2 knows they exist:
```bash
source install/setup.bash
```

Congratulations, you're ready to run your launch files.


## Development Notes


When updating only particular packages and to avoid having to build every package, run:
```
colcon build --packages-select [package_name]
```

Note: Use --symlink to avoid having to repeatedly rebuild the ROS2 packages

