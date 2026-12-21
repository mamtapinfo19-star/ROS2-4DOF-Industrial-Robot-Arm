# ROS 2 – 4-DOF Industrial Robotic Arm

A 4-DOF industrial robotic arm modeled using **URDF** and visualized in **ROS 2 Humble** using **RViz2**.

## Project Overview

This project demonstrates the modeling and visualization of a four-degree-of-freedom robotic arm using the Robot Operating System 2 (ROS 2).

The robot is described using URDF and visualized in RViz2. Its four revolute joints can be controlled interactively using the Joint State Publisher GUI.

## Objectives

- Design a 4-DOF industrial robotic arm.
- Create the robot structure using URDF.
- Define links, joints, joint axes, and motion limits.
- Visualize the robot model in RViz2.
- Test joint movements using interactive sliders.
- Verify the robot's TF frame relationships.

## Technologies Used

- ROS 2 Humble
- Ubuntu 22.04
- URDF (Unified Robot Description Format)
- RViz2
- Python
- TF2
- Joint State Publisher GUI

## Robot Structure

The robot consists of the following links:

1. `base_link`
2. `shoulder_link`
3. `upper_arm_link`
4. `forearm_link`
5. `wrist_link`
6. `end_effector_link`

### Degrees of Freedom

The robot has four revolute joints:

| Joint | Description |
|---|---|
| joint1_base | Base rotation |
| joint2_shoulder | Shoulder movement |
| joint3_elbow | Elbow movement |
| joint4_wrist | Wrist movement |

A fixed joint connects the end effector to the wrist.

## Project Structure

```text
ROS2-4DOF-Industrial-Robot-Arm/
├── CMakeLists.txt
├── package.xml
├── launch/
│   └── display.launch.py
├── rviz/
│   └── robot_arm.rviz
├── urdf/
│   └── robot_arm.urdf
├── screenshots/
│   ├── 01_Robot_Model.png
│   ├── 02_Joint_Control.png
│   └── TF_Tree.pdf
├── README.md
├── LICENSE
└── ROS2_4DOF_Industrial_Robot_Arm_Report_Mamta_Prajapati.pdf
```

## Installation and Execution

### 1. Prerequisites

Install ROS 2 Humble on Ubuntu 22.04 and ensure that the required ROS 2 packages are available.

### 2. Clone the Repository

```bash
git clone https://github.com/mamtapinfo19-star/ROS2-4DOF-Industrial-Robot-Arm.git
```

### 3. Create a ROS 2 Workspace

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

Move or copy the cloned `ROS2-4DOF-Industrial-Robot-Arm` package contents into a package directory named `industrial_robot_arm`.

### 4. Build the Package

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select industrial_robot_arm
```

### 5. Source the Workspace

```bash
source ~/ros2_ws/install/setup.bash
```

### 6. Launch the Robot

```bash
ros2 launch industrial_robot_arm display.launch.py
```

## Project Results

- Successfully created and parsed the URDF robot model.
- Visualized the robotic arm in RViz2.
- Tested all four revolute joints using interactive sliders.
- Verified the TF frame chain from the base to the end effector.

## Screenshots

### Robot Model in RViz2

![Robot Model](screenshots/01_Robot_Model.png)

### Joint Movement Control

![Joint Control](screenshots/02_Joint_Control.png)

### TF Tree

See `screenshots/TF_Tree.pdf` for the robot's TF frame hierarchy.

## Project Report

The detailed project report is available in the repository:

`ROS2_4DOF_Industrial_Robot_Arm_Report_Mamta_Prajapati.pdf`

## Author

**Mamta Prajapati**

## License

This project is licensed under the MIT License.
