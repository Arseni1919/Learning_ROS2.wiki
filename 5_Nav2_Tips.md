[🏠 Home](https://github.com/Arseni1919/Learning_ROS2/wiki/Home)

# Nav2 Tips

This document provides a collection of useful tips, commands, and concepts for working with the ROS 2 Navigation Stack (Nav2).

## Tutorials and Documentation

- **Behavior Tree (BT) Tutorials**: [Getting Started with Behavior Trees](https://www.behaviortree.dev/docs/tutorial-basics/tutorial_01_first_tree)
- **Configuring EKF (robot_localization)**: [EKF Configuration Guide](https://docs.ros.org/en/melodic/api/robot_localization/html/configuring_robot_localization.html)
- **Sample EKF Configuration**: [ekf.yaml on GitHub](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/params/ekf.yaml)
- **Preparing Sensor Data for robot_localization**: [Sensor Data Preparation Guide](https://docs.ros.org/en/melodic/api/robot_localization/html/preparing_sensor_data.html#odometry)

## Core Concepts

![Screenshot from 2025-07-26 21-29-04.png](pics/Screenshot%20from%202025-07-26%2021-29-04.png)

### Required TF Transformations

Nav2 requires the following transform tree to be published:

```
map → odom → base_link → <sensor_frame>
```

- `map → odom`: Usually published by a localization system like AMCL or SLAM.
- `odom → base_link`: Published by an odometry source (e.g., wheel encoders, IMU).
- `base_link → <sensor_frame>`: Published by a `robot_state_publisher` based on your URDF.

### Costmap Layers

The costmap consists of multiple layers that contribute to a cell's overall cost. The package is plugin-based, allowing for custom layers.

- **Static Layer**: Represents the static map, usually from a SLAM-generated map published to the `/map` topic.
- **Obstacle Layer**: Includes objects detected by sensors publishing `LaserScan` or `PointCloud2` messages.
- **Voxel Layer**: Similar to the obstacle layer but handles 3D data from `LaserScan` or `PointCloud2`.
- **Range Layer**: Incorporates information from sonar and infrared sensors.
- **Inflation Layer**: Adds a cost buffer around lethal obstacles to account for the robot's geometry and prevent collisions.

### Robot Footprint

The robot's footprint can be defined in two ways:

- `robot_radius`: A simple circular approximation.
- `footprint`: A more accurate polygon representing the robot's actual shape.

If both are defined, the `footprint` polygon is used. The footprint can be dynamically updated via the `~/footprint` topic to reflect changes in the robot's shape (e.g., moving a manipulator).

## Launching and Running

### Launching SLAM

To bring up `slam_toolbox` for mapping:

```bash
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true
```

### Launching Nav2 Stack

To launch the full Nav2 stack, run these commands in order, waiting for each to initialize:

1.  **Launch Robot Description, RViz, and Gazebo**:
    ```bash
    ros2 launch ros_gz_example_bringup diff_drive.launch.py
    ```

2.  **Launch SLAM Toolbox** (wait for "Registering sensor" in the logs):
    ```bash
    ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true
    ```

3.  **Launch Nav2** (wait for "Creating bond timer" in the logs):
    ```bash
    ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true
    ```

## Visualization

### Visualizing Costmap Voxels

To visualize the voxel representation of detected objects in RViz, run:

```bash
ros2 run nav2_costmap_2d nav2_costmap_2d_markers voxel_grid:=/local_costmap/voxel_grid visualization_marker:=/my_marker
```

## Nav2 Nodes

### Round Robin

[Nav2 Docs | Control: RoundRobin](https://docs.nav2.org/behavior_trees/overview/nav2_specific_nodes.html#control-roundrobin)


## Profiling
- Run:
```bash
valgrind --tool=callgrind ros2 run <package> <executable>
```
- Run your ROS2 scenario (publish topics, call services, etc.)
- Stop profiling with callgrind_control -d or Ctrl+C
- Run:
```bash
kcachegrind callgrind.out.<pid> to analyze results
```


## Essential Nav2 Documentation

### General Tutorials

- **[Rotation Shim Controller](https://docs.nav2.org/tutorials/docs/using_shim_controller.html)**: Rotate in place before movement
- **[Dynamic Object Following](https://docs.nav2.org/tutorials/docs/navigation2_dynamic_point_following.html)**: A simple BT structure to follow somebody
- **[Keepout Zones Filter](https://docs.nav2.org/tutorials/docs/navigation2_with_keepout_filter.html)**: Filter for costmaps to define no-go areas
- **[Speed Limits Filter](https://docs.nav2.org/tutorials/docs/navigation2_with_speed_filter.html)**: Filter for costmaps to enforce speed restrictions
- **[Docking Server](https://docs.nav2.org/tutorials/docs/using_docking.html)**: Automated docking capabilities
- **[Adding a Smoother to BT](https://docs.nav2.org/tutorials/docs/adding_smoother.html)**: Adding a smoother right after Path Planner completes
- **[Collision Monitor](https://docs.nav2.org/tutorials/docs/using_collision_monitor.html)**: Real-time collision detection and response
- **[Denoise Layer](https://docs.nav2.org/tutorials/docs/filtering_of_noise-induced_obstacles.html)**: Filtering noise-induced obstacles ([Config Guide](https://docs.nav2.org/configuration/packages/costmap-plugins/denoise.html#denoise))
- **[Camera Calibration](https://docs.nav2.org/tutorials/docs/camera_calibration.html)**: Camera setup and calibration procedures
- **[Profiling](https://docs.nav2.org/tutorials/docs/get_profile.html)**: Performance analysis and optimization
- **[Docker in ROS](https://docs.nav2.org/tutorials/docs/docker_dev.html)**: Development environment setup with Docker

### Core Documentation

- **[Configuration Guide](https://docs.nav2.org/configuration/index.html)**: Comprehensive configuration reference for all Nav2 components
- **[Behavior Trees](https://docs.nav2.org/behavior_trees/index.html)**: Complete guide to Nav2's behavior tree system
- **[Navigation Plugins](https://docs.nav2.org/plugins/index.html)**: Available plugins and how to create custom ones
- **[Simple Commander API](https://docs.nav2.org/commander_api/index.html)**: Python API for programmatic navigation control

---

[🏠 Home](https://github.com/Arseni1919/Learning_ROS2/wiki/Home)