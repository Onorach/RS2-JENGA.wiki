# Project JENGA: The Robotic Solver

## Overview

Project JENGA addresses two classic frustrations: finding a worthy Jenga opponent and enduring the tedious rebuild after every game. The solution pairs an Intel RealSense RGB-D camera with a UR3/UR3e collaborative robot to perceive, pick, and place blocks with precision — no human interaction required.

---

## Key Features / Subsystems

| Subsystem | Description |
|---|---|
| **Subsystem 1 — Perception and Mapping** | Accurately perceives Jenga block locations and the overall tower structure using a RealSense camera. |
| **Subsystem 2 — Motion Planning and Control** | Plans safe robot paths to ensure movement does not destabilise or collapse the tower. |
| **Subsystem 3 — Interaction and Execution** | Provides operator control via a GUI, including robot state monitoring, target block selection, and safety overrides. |

---

## Dependencies

### Hardware

- **Robot:** UR3 / UR3e Collaborative Robot
- **Camera:** Intel RealSense Camera
- **Gripper:** OnRobot Gripper
- **Miscellaneous:** Ethernet cable, Jenga game set, and a laptop with an Ethernet port

### Software

- **Operating System:** Linux
- **Robotic Framework:** ROS2 (Humble)
- **Version Control:** GitHub
- **Python Libraries:** `Tkinter`, `OpenCV`, `CvBridge`, `PIL/Pillow`, `std_srvs`, `pyrealsense2`, `realsense2_camera`

---

## Installation

### Hardware Setup

1. Mount the Intel RealSense Camera using the bracket to achieve a 3rd-person viewing position overlooking the work area.
2. Attach the OnRobot Gripper to the end of the UR3/UR3e robot arm.
3. Connect the robot to the laptop via Ethernet cable.

### Software Setup

```bash
# Clone the repository
git clone https://github.com/Onorach/RS2-JENGA.git
cd RS2-JENGA

# Install dependencies and build
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

---

## Running the System

Each command below must be run in a **separate terminal** after sourcing the workspace (`source install/setup.bash`).

**Step 1 — Launch the RealSense Camera Node:**
```bash
ros2 launch realsense2_camera rs_launch.py \
  depth_module.depth_profile:=640x480x30 \
  rgb_camera.color_profile:=640x480x30
```

**Step 2 — Launch Vision Processing (Perception):**
```bash
python3 src/perception/play_live.py
```

**Step 3 — Launch the JENGA Interface (GUI):**
```bash
python3 src/interaction_execution/GUI.py
```

**Step 4 - Launch robot control, visualisation, and motion planning:**
Three-Terminal Method

Terminal 1 — Robot driver

Real hardware (complete [Section 4.3](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2:-Motion-Planning-&-Control#43-real-robot-startup-procedure-teach-pendant) first):

```bash
ros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  robot_ip:=XXX.XXX.XXX.XXX \
  launch_rviz:=false
```

Simulation / mock hardware:

```bash
ros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  use_fake_hardware:=true \
  launch_rviz:=false
```

Terminal 2 — MoveIt2 (move_group + RViz)

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  launch_rviz:=true \
  launch_servo:=false
```

Wait for You can start planning now! in the terminal before proceeding.

Terminal 3 — Motion planning stack (MTC servers + exclusion zones + e-stop)

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch motion_planning motion_planning.launch.py
```

### Expected Outcome

The GUI will launch with a banner titled **"JENGA Tower Interface"**, displaying:
- A live colour camera feed
- A robot state string (defaults to `"No Robot State received"`)
- A sidebar containing **Gripper Overrides**, **Next Goal** selection, and the **ESTOP** button

Robot control, visualisation, and motion planning nodes will activate allowing for movement commands and motion planning requests to be passed to the robot.

---