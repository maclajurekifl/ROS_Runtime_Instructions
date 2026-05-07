# Runtime Procedure and Launch Sequence (Basic)

This document is meant to be short and practical: **how to run each workspace**, and the **most common launch arguments** you will use.

---

## `ROS_Deploy` (host / full stack)

**Typical use**: full processing stack (Livox + EKF + NDT **or** FAST‑LIO + optional keyframe map + RViz).

### Run

```bash
source /opt/ros/humble/setup.bash
source ~/ROS_Deploy/install/setup.bash
ros2 launch ros_project_bringup launch_slam.launch.py
```

### Common launch arguments

| Argument | Typical values | What it does |
|---|---|---|
| `launch_sensors` | `true` / `false` | If `false`, do **not** start Livox/Microstrain on this machine (assume topics come over DDS). |
| `start_livox_driver` | `true` / `false` | Start/skip Livox node (useful if Livox already running elsewhere). |
| `start_rviz` | `true` / `false` | Start RViz or run headless. |
| `use_lidar_fusion` | `true` / `false` | If `false`, EKF runs without LiDAR correction. |
| `use_lio` | `true` / `false` | If `true`, uses FAST‑LIO path for `/lidar/odom` (and replaces NDT). |
| `start_keyframe_map` | `true` / `false` | Start/skip keyframe map backend. |
| `keyframe_loop_closure_enable` | `true` / `false` | Enable/disable loop closure logic (only matters if keyframe map is on). |
| `start_pose_graph` | `true` / `false` | Start/skip pose graph optimisation (keyframe backend). |
| `ekf_lidar_fuse_z_from_odom` | `auto` / `true` / `false` | Whether EKF should fuse z from LiDAR odom (common: `auto`). |
| `bringup_config` | file path | Override/merge YAML on top of default bringup config. |

---

## `ROS_Robot_Humble` (robot / sensors-only bringup, Humble)

**Typical use**: robot publishes Livox + Microstrain + static transforms (no heavy SLAM).

### Run

```bash
source /opt/ros/humble/setup.bash
source ~/ROS_Robot_Humble/install/setup.bash
ros2 launch ros_robot_bringup robot_sensors.launch.py
```

### Common launch arguments

| Argument | Typical values | What it does |
|---|---|---|
| `config_file` | file path | Main bringup YAML (defaults to package `robot_sensors_bringup.yaml`). |
| `overrides_file` | file path / empty | Optional “patch” YAML merged on top (quick per-robot edits). |

### Main tuning file

- `ROS_Robot_Humble/src/ros_robot_bringup/config/robot_sensors_bringup.yaml`  
  (controls Livox include, `livox_extrinsic_*`, Microstrain enable/port/rates, `imu_mount_*`, etc.)

---

## `ROS_Robot` (robot / sensors-only bringup, Foxy)

**Typical use**: same as Humble robot bringup but for Foxy APIs.

### Run

```bash
source /opt/ros/foxy/setup.bash
source ~/livox_ws/install/setup.bash   # if your livox driver overlay is here
source ~/ROS_Robot/install/setup.bash
ros2 launch ros_robot_bringup robot_sensors.launch.py
```

### Common launch arguments

| Argument | Typical values | What it does |
|---|---|---|
| `config_file` | file path | Main bringup YAML (defaults to package `robot_sensors_bringup.yaml`). |
| `overrides_file` | file path / empty | Optional patch YAML merged on top. |

### Main tuning file

- `ROS_Robot/src/ros_robot_bringup/config/robot_sensors_bringup.yaml`

