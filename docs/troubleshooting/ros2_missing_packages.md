# Missing ROS2 Packages

If you get an error that a package is missing in ROS2 upon launching, it's likely a Docker File or broken package issue.

- [Add that ROS2 package](../software/ros/package_xml.html#adding-a-package) to the `package.xml` of the package you are launching.
- Ensure that it's not being skipped under `--skip-keys` in the Docker File.
- If all else fails, manually add it as an `apt` package as a line in the Docker File:
```dockerfile
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    (...other packages)
    ros-${ROS_DISTRO}-ros-missing-package \
    && rm -rf /var/lib/apt/lists/*
```

Ensure you rebuild the Docker container.