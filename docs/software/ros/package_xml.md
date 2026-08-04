# Package.xml Files

## Adding A Package
Add a ROS2 package to the `package.xml` of the package you are launching so that `rosdep` can find it in the build step in the Docker File:
```xml
<!-- For C++ (ament_cmake) packages and packages used during compilation, use depend -->
<depend>missing_ros2_cpp_package</depend>

<!-- For Python ament_python packages and packages that only need to be built at execution, use exec_depend -->
<exec_depend>missing_ros2_python_package</depend>
```
