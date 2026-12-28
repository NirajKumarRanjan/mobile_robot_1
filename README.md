<div align="center">

# 🤖 Mobile Robot Simulation | ROS Noetic + Gazebo Classic

**A differential-drive mobile robot model for URDF visualization, Gazebo simulation, LiDAR sensing, and TF learning.**

<p>
  <img src="https://img.shields.io/badge/ROS-Noetic-blue?logo=ros" alt="ROS Noetic" />
  <img src="https://img.shields.io/badge/Ubuntu-20.04-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu 20.04" />
  <img src="https://img.shields.io/badge/Gazebo-Classic-orange" alt="Gazebo Classic" />
  <img src="https://img.shields.io/badge/Description-URDF-success" alt="URDF" />
  <img src="https://img.shields.io/badge/Package-catkin-lightgrey" alt="Catkin" />
</p>

<p>
  <a href="#-features">Features</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-tf-architecture">TF Architecture</a> •
  <a href="#-topics-and-frames">Topics & Frames</a> •
  <a href="#-repository-structure">Repository</a>
</p>

</div>

---

## 🎯 Overview

This repository contains a ROS 1 mobile robot package named **`mobile_robot_1`**. The robot is described using URDF and can be visualized in RViz or spawned in Gazebo Classic.

The Gazebo model represents a differential-drive mobile robot with two powered wheels, front and rear caster wheels, and a 2D LiDAR sensor. The Gazebo diff-drive plugin receives velocity commands, simulates the wheel motion, publishes odometry, and can publish the drive-wheel joint states. The LiDAR plugin publishes laser scans for visualization and future SLAM/navigation experiments.

> **Learning objective:** understand how a robot model, joint states, `robot_state_publisher`, Gazebo odometry, and TF frames work together in a ROS mobile-robot system.

## ✨ Features

| Feature | Description |
|---|---|
| 🧩 URDF robot model | Separate URDF descriptions for RViz visualization and Gazebo simulation |
| 🛞 Differential drive | Two driven wheels controlled through `libgazebo_ros_diff_drive.so` |
| 🛞 Caster wheels | Front and rear caster links included in the Gazebo model |
| 📡 LiDAR simulation | Gazebo ray sensor publishing `/scan` with frame `lidar_link` |
| 🔄 Odometry and TF | Gazebo plugin publishes odometry and the `odom → base_footprint` transform |
| 🦾 Robot state publishing | `robot_state_publisher` publishes transforms defined by the URDF and joint states |
| 🖥️ RViz configuration | A saved RViz configuration is provided in `config/robot_design.rviz` |

## 🧰 Requirements

The package is intended for the following environment:

- Ubuntu 20.04
- ROS 1 Noetic
- Gazebo Classic
- Catkin workspace

Install the main ROS dependencies:

```bash
sudo apt update
sudo apt install -y \
  ros-noetic-desktop-full \
  ros-noetic-gazebo-ros-pkgs \
  ros-noetic-robot-state-publisher \
  ros-noetic-joint-state-publisher \
  ros-noetic-teleop-twist-keyboard
```

## 🚀 Quick Start

<details open>
<summary><strong>1. Clone the repository and build the package</strong></summary>

Create a Catkin workspace if you do not already have one:

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
```

Clone this repository into `src`:

```bash
git clone <YOUR_REPOSITORY_URL>
```

The `mobile_robot_1` ROS package directory must be inside `~/catkin_ws/src/`. Then build:

```bash
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
source devel/setup.bash
```

To source the workspace automatically in new terminals:

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

</details>

<details>
<summary><strong>2. Visualize the URDF robot in RViz</strong></summary>

Terminal 1 — start the robot description and joint-state publishers:

```bash
roslaunch mobile_robot_1 robot_rviz.launch
```

Terminal 2 — start RViz with the supplied configuration:

```bash
rosrun rviz rviz -d "$(rospack find mobile_robot_1)/config/robot_design.rviz"
```

The RViz launch file loads `robot_rviz.urdf`, starts `robot_state_publisher` and `joint_state_publisher`, and publishes a fixed `map → base_footprint` transform for this standalone visualization case.

</details>

<details>
<summary><strong>3. Spawn the robot in Gazebo Classic</strong></summary>

```bash
roslaunch mobile_robot_1 robot_gazebo.launch
```

This launch file starts the Gazebo empty world, loads `robot_gazebo.urdf` into `robot_description`, starts `robot_state_publisher`, and spawns the robot model.

</details>

<details>
<summary><strong>4. Drive the robot using keyboard teleoperation</strong></summary>

With Gazebo running, open another terminal:

```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

The keyboard teleoperation node publishes velocity commands to `/cmd_vel`, which is the command topic configured in the Gazebo diff-drive plugin.

</details>

## 🧭 TF Architecture

The same robot model can be used in different TF configurations. The following diagrams illustrate four common ROS 1 cases. They are **conceptual TF references**: the repository currently includes the basic RViz and Gazebo launch files; GMapping, AMCL, and the navigation stack are not included as launch configurations in this package.

<details>
<summary><strong>Case 1 — URDF visualization in RViz</strong></summary>

A standalone visualization does not estimate odometry or localization. The `joint_state_publisher` supplies movable-joint values for visualization, while `robot_state_publisher` uses the URDF and joint states to publish robot-link transforms.

![TF tree for URDF visualization in RViz](docs/images/01_simple_urdf_rviz.png)

**In this repository:** `robot_rviz.launch` directly publishes `map → base_footprint` as a fixed transform. It does not create an `odom` frame in this visualization-only case.

</details>

<details>
<summary><strong>Case 2 — URDF with Gazebo simulation</strong></summary>

The Gazebo diff-drive plugin publishes `odom → base_footprint` and, when enabled, the two drive-wheel joint states. `robot_state_publisher` publishes the URDF link transforms.

![TF tree for URDF in Gazebo](docs/images/02_urdf_gazebo.png)

A fixed `map → odom` transform may be added for a simple RViz reference when no SLAM or localization node is running. Do not keep that static transform when GMapping or AMCL is responsible for publishing the same transform.

</details>

<details>
<summary><strong>Case 3 — Gazebo with GMapping SLAM</strong></summary>

GMapping estimates the robot pose relative to the map and publishes `map → odom`. The Gazebo diff-drive plugin continues to provide `odom → base_footprint`.

![TF tree for Gazebo with GMapping](docs/images/03_gazebo_gmapping.png)

</details>

<details>
<summary><strong>Case 4 — Gazebo with AMCL and navigation</strong></summary>

AMCL estimates the robot pose in the known map and publishes `map → odom`. The Gazebo diff-drive plugin provides `odom → base_footprint`; the robot model transforms are supplied by `robot_state_publisher`.

![TF tree for Gazebo with AMCL navigation](docs/images/04_gazebo_amcl_navigation.png)

</details>

### Who publishes each transform?

| Transform | Typical publisher in this setup |
|---|---|
| `map → odom` (basic Gazebo-only visualization) | Optional `static_transform_publisher` |
| `map → odom` (SLAM) | `slam_gmapping` / GMapping |
| `map → odom` (localization) | AMCL |
| `odom → base_footprint` | `gazebo_ros_diff_drive` plugin |
| `base_footprint → base_link` | `robot_state_publisher` from the fixed URDF joint |
| `base_link → wheel / caster / lidar links` | `robot_state_publisher` from URDF joints and `/joint_states` where required |

**Important:** only one node should publish a particular TF edge. Do not run a static `map → odom` publisher together with GMapping or AMCL. Also, do not run `joint_state_publisher` as a second source for the same drive-wheel joints when the Gazebo diff-drive plugin is already publishing those joint states.

## 📡 Topics and Frames

### Main topics

| Topic | Message type | Purpose / source |
|---|---|---|
| `/cmd_vel` | `geometry_msgs/Twist` | Velocity command input to the Gazebo diff-drive plugin |
| `/odom` | `nav_msgs/Odometry` | Odometry published by the Gazebo diff-drive plugin |
| `/joint_states` | `sensor_msgs/JointState` | Drive-wheel states when `publishWheelJointState` is enabled |
| `/scan` | `sensor_msgs/LaserScan` | LiDAR scan published by the Gazebo laser plugin |

### Main robot frames

```text
map                         (only when a map/reference publisher is running)
 └── odom                    (static reference, GMapping, or AMCL)
      └── base_footprint     (Gazebo diff-drive plugin in simulation)
           └── base_link     (fixed URDF joint)
                ├── left_wheel
                ├── right_wheel
                ├── caster_wheel_front
                ├── caster_wheel_back
                └── lidar_link
```

The exact transform tree depends on which launch configuration is active. The Gazebo model uses `lidar_link` as the LiDAR frame and publishes the scan on `/scan`.

### Useful inspection commands

```bash
# List active topics
rostopic list

# Inspect simulated odometry
rostopic echo /odom

# Inspect joint states from the Gazebo plugin
rostopic echo /joint_states

# Inspect LiDAR data
rostopic echo /scan

# Check the odometry transform
rosrun tf tf_echo odom base_footprint

# Generate a TF tree diagram
rosrun tf view_frames
```

## 📁 Repository Structure

```text
mobile_robot_1/
├── config/
│   └── robot_design.rviz       # RViz display configuration
├── launch/
│   ├── robot_rviz.launch       # URDF + joint-state publishers + RViz reference TF
│   └── robot_gazebo.launch     # Gazebo world + robot spawning
├── urdf/
│   ├── robot_rviz.urdf         # Lightweight model for RViz visualization
│   └── robot_gazebo.urdf       # Gazebo model with wheels, casters and LiDAR
├── CMakeLists.txt
└── package.xml

docs/
└── images/                     # Four TF architecture diagrams used in this README
```

## ⚙️ Gazebo Diff-Drive Plugin Configuration

The Gazebo URDF configures the plugin `libgazebo_ros_diff_drive.so`. The important settings are:

```xml
<leftJoint>left_wheel_joint</leftJoint>
<rightJoint>right_wheel_joint</rightJoint>
<wheelSeparation>0.4</wheelSeparation>
<wheelDiameter>0.10</wheelDiameter>
<commandTopic>cmd_vel</commandTopic>
<odometryTopic>odom</odometryTopic>
<odometryFrame>odom</odometryFrame>
<robotBaseFrame>base_footprint</robotBaseFrame>
<publishOdomTF>true</publishOdomTF>
<publishWheelTF>false</publishWheelTF>
<publishWheelJointState>true</publishWheelJointState>
```

<blockquote>
<strong>⚠️ Check before launching:</strong> the uploaded `robot_gazebo.urdf` currently contains the tag `<code>&lt;wheelSepration&gt;</code>` (misspelled). The Gazebo ROS diff-drive plugin expects `<code>&lt;wheelSeparation&gt;</code>`. Correct the spelling in `urdf/robot_gazebo.urdf`; otherwise the configured 0.4 m wheel separation may not be read and the plugin may use its default value.
</blockquote>

The plugin's `publishWheelJointState` option is enabled in the supplied URDF. Therefore, the plugin itself publishes the two drive-wheel states on `/joint_states`; a separate `joint_state_publisher` is not required for those same wheels during Gazebo simulation. `publishWheelTF` is disabled to avoid a second publisher for wheel-link transforms, which are instead generated by `robot_state_publisher` from the URDF and joint states.

## 🛠️ Troubleshooting

<details>
<summary><strong>Robot model does not appear in RViz</strong></summary>

- Confirm `robot_description` is loaded: `rosparam get /robot_description`.
- Confirm `robot_state_publisher` is running: `rosnode list`.
- Check that the RViz **Fixed Frame** matches a frame in the active TF tree. The supplied RViz configuration uses `map`.
- Check for errors in the terminal running the launch file.

</details>

<details>
<summary><strong>Wheel transforms are missing in Gazebo/RViz</strong></summary>

- Confirm `<publishWheelJointState>true</publishWheelJointState>` is present in the Gazebo diff-drive plugin.
- Confirm `robot_state_publisher` is running and subscribed to `/joint_states`.
- Keep `<publishWheelTF>false</publishWheelTF>` when `robot_state_publisher` is publishing the wheel transforms.
- Do not run a second joint-state publisher for the same wheel joints.

</details>

<details>
<summary><strong>TF reports that a frame does not exist</strong></summary>

- Inspect the active tree with `rosrun tf view_frames`.
- For Gazebo-only operation, check that the plugin publishes `odom → base_footprint`.
- If RViz uses `map` as its fixed frame, make sure a valid `map → odom` transform exists, or use `odom` as the Fixed Frame when no map/localization layer is active.
- Do not publish the same transform from multiple nodes.

</details>

<details>
<summary><strong>Robot motion or odometry does not match expected behavior</strong></summary>

- Verify left/right wheel joint names in the plugin match the URDF exactly.
- Correct the `wheelSepration` spelling to `wheelSeparation`.
- Verify wheel diameter and wheel separation against the physical dimensions of the model.
- Confirm teleoperation commands reach `/cmd_vel`.

</details>

## 📚 References

- [ROS Noetic documentation](http://wiki.ros.org/noetic)
- [URDF documentation](http://wiki.ros.org/urdf)
- [robot_state_publisher](http://wiki.ros.org/robot_state_publisher)
- [Gazebo ROS packages — Noetic source](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/noetic-devel)
- [Gazebo ROS diff-drive plugin implementation](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/noetic-devel/gazebo_plugins/src/gazebo_ros_diff_drive.cpp)

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome. Please open an issue describing the problem or submit a pull request with a clear explanation of the change.

---

<div align="center">

**Built for learning and experimenting with ROS-based mobile robotics.**

<sub>ROS 1 • URDF • TF • RViz • Gazebo Classic • Differential Drive • LiDAR</sub>

</div>
