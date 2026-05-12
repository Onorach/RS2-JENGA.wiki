# Motion Planning & Control

> **Subsystem owner:** Motion Planning & Control
> **Packages:** [`motion_planning`](#package-motion_planning) · [`jenga_interfaces`](#package-jenga_interfaces) · [`mtc_jenga_servers`](#package-mtc_jenga_servers)
> **Robot:** UR3e + OnRobot RG2 · **Middleware:** ROS 2 Humble · **Planner:** MoveIt2 + MoveIt Task Constructor

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Dependencies](#2-dependencies)
   - [Hardware](#21-hardware)
   - [Software](#22-software)
3. [Installation](#3-installation)
   - [Hardware Setup](#31-hardware-setup)
   - [Software Installation](#32-software-installation)
4. [Running the System](#4-running-the-system)
   - [Three-Terminal Method](#41-three-terminal-method)
   - [One-Command Bringup](#42-one-command-bringup-recommended)
   - [Real Robot Startup Procedure](#43-real-robot-startup-procedure-teach-pendant)
   - [Running the Full Tower Sequence](#44-running-the-full-jenga-tower-sequence)
   - [Single Block Extract-to-Top](#45-single-block-extract-to-top)
5. [Subsystem Specifics](#5-subsystem-specifics)
   - [Package: jenga\_interfaces](#package-jenga_interfaces)
   - [Package: mtc\_jenga\_servers](#package-mtc_jenga_servers)
   - [Package: motion\_planning](#package-motion_planning)
6. [Troubleshooting & FAQs](#6-troubleshooting--faqs)

---

## 1. Project Overview

RS2-JENGA is a ROS 2 workspace for controlling a UR3e robot arm to autonomously play the Jenga block-stacking game. It supports Gazebo simulation and real hardware, with motion planning via MoveIt2 / MoveIt Task Constructor (MTC).

### Subsystem Map

| Package | Language | Role | Status |
|---|---|---|---|
| `motion_planning` | Python | High-level sequencers, planning scene, exclusion zones, GUI | **Active** |
| `jenga_interfaces` | CMake | Custom ROS 2 action & service message definitions | **Active** |
| `mtc_jenga_servers` | C++ | MTC action servers (pick/place, extract, probe, arm-ready) | **Active** |
| `ur3e_controller` | Python | Legacy joint-trajectory control & sim launch files | ⚠️ Not used in current iteration |
| `perception` | Python | Camera-based block detection and tower analysis | Other team |
| `interaction_perception` | Python | High-level GUI coordinating perception and planning | Other team |

---

## 2. Dependencies

### 2.1 Hardware

| Component | Model | Notes |
|---|---|---|
| Robot Arm | Universal Robots UR3e | 6-DOF collaborative arm |
| Gripper | OnRobot RG2 | 2-finger adaptive gripper, connected via URCap |
| Compute | Ubuntu 22.04 laptop/desktop | Ethernet-connected to robot |
| Camera | RGB camera | Used by perception subsystem |
| Network | Gigabit Ethernet | Default robot IP: `192.168.56.101` |

### 2.2 Software

| Dependency | Version | Purpose |
|---|---|---|
| Ubuntu | 22.04 LTS (Jammy) | OS |
| ROS 2 | Humble Hawksbill | Middleware |
| MoveIt2 | Humble release | Motion planning framework |
| MoveIt Task Constructor | `moveit_task_constructor` (Humble) | Task-level manipulation planning |
| `ur_onrobot_control` | Custom (same workspace) | UR3e + RG2 driver & hardware interface |
| `ur_onrobot_moveit_config` | Custom (same workspace) | SRDF / kinematics config for MoveIt2 |
| `ur_robot_driver` | Humble | Universal Robots ROS 2 driver |
| `ur_description` | Humble | UR3e URDF/xacro models |
| Python | 3.10+ | `motion_planning` package runtime |
| `python3-pykdl` | apt (Humble) | Kinematics for legacy RMRC planner |
| `kdl_parser_py` | apt (Humble) | URDF-to-KDL tree parser |
| `urdf_parser_py` | apt / pip | URDF parsing |
| `numpy` | ≥ 1.21 | Numerical routines |
| `python3-yaml` | system | YAML config loading |
| `tf2_geometry_msgs` | Humble | TF2 pose transforms in Python |

---

## 3. Installation

### 3.1 Hardware Setup

- **Mounting:** Mount the UR3e on a stable surface and record its height above the world frame. This becomes `base_height` in the launch arguments (default `0.0` — adjust if the robot is elevated).
- **Gripper:** Attach the OnRobot RG2 and install the OnRobot URCap on the teach pendant.
- **Network:** Connect the laptop and UR3e to the same subnet. The default robot IP is `192.168.56.101`; update launch arguments if different.
- **Workspace:** Place the Jenga tower and block stock within the workspace boundaries defined in [`ur3e_workspace.yaml`](../src/motion_planning/config/ur3e_workspace.yaml).

### 3.2 Software Installation

**Step 1 — Install ROS 2 Humble**

Follow the [official Ubuntu install guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html), then:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

**Step 2 — Install MoveIt2 and MTC**

```bash
sudo apt install -y \
  ros-humble-moveit \
  ros-humble-moveit-task-constructor-core \
  ros-humble-moveit-task-constructor-msgs
```

**Step 3 — Clone the workspace**

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/Onorach/RS2-JENGA.git .

# Also clone ur_onrobot_control and ur_onrobot_moveit_config into src/
# (obtain from your team's repository)
```

**Step 4 — Install Python and system dependencies**

```bash
sudo apt install -y \
  python3-pykdl python3-yaml python3-numpy \
  ros-humble-kdl-parser-py \
  ros-humble-urdf-parser-py \
  ros-humble-tf2-geometry-msgs \
  ros-humble-ur-robot-driver
```

**Step 5 — Install ROS dependencies**

```bash
cd ~/ros2_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

**Step 6 — Build**

Build in dependency order:

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash

colcon build --packages-select \
  jenga_interfaces \
  mtc_jenga_servers \
  motion_planning \
  ur_onrobot_control \
  ur_onrobot_moveit_config

source install/setup.bash
```

> **Tip:** Add `source ~/ros2_ws/install/setup.bash` to `~/.bashrc` so you don't have to source it each session.

---

## 4. Running the System

### 4.1 Three-Terminal Method

**Terminal 1 — Robot driver**

*Real hardware (complete [Section 4.3](#43-real-robot-startup-procedure-teach-pendant) first):*

```bash
ros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  robot_ip:=192.168.56.101 \
  use_fake_hardware:=false \
  launch_rviz:=false
```

*Simulation / mock hardware:*

```bash
ros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  use_fake_hardware:=true \
  launch_rviz:=false
```

**Terminal 2 — MoveIt2 (move_group + RViz)**

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  launch_rviz:=true \
  launch_servo:=false
```

Wait for `You can start planning now!` in the terminal before proceeding.

**Terminal 3 — Motion planning stack (MTC servers + exclusion zones + e-stop)**

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch motion_planning motion_planning.launch.py \
  planner:=mtc \
  mtc_server_mode:=single_pose \
  joint_trajectory_action:=/scaled_joint_trajectory_controller/follow_joint_trajectory \
  publish_world_to_base_tf:=true \
  base_height:=0.0 \
  base_yaw:=0.0
```

---

### 4.2 One-Command Bringup (Recommended)

After configuring the hardware parameters in `ur_onrobot_mtc_bringup.launch.py`:

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch motion_planning ur_onrobot_mtc_bringup.launch.py
```

Key arguments to set: `use_fake_hardware`, `robot_ip`, `base_height`, `base_yaw`, `motion_planning_delay_sec`.

---

### 4.3 Real Robot Startup Procedure (Teach Pendant)

1. Press the red power button (bottom-left). If first time, confirm the configuration.
2. Press **On**, then **Start** once available.
3. Press **Exit** to leave the startup screen.
4. Navigate to **Installation → URCaps → External Control**. Enter the laptop IP.
5. Navigate to **Program → URCaps** → press **External Control** once.
6. Press **Play** on the program screen.

**Shutdown procedure:**
1. Press the green button (normal mode).
2. Press the red **Off** button.
3. Power off the tablet; choose **Do not save** if prompted.

---

### 4.4 Running the Full Jenga Tower Sequence

Once all three terminals are running, start the 18-step pick-and-place sequence (6 layers × 3 blocks):

```bash
ros2 run motion_planning jenga_tower_mtc_sequencer \
  --ros-args -p pre_wait_sec:=8.0
```

Block positions are read from [`config/jenga_tower_mtc_layout.yaml`](../src/motion_planning/config/jenga_tower_mtc_layout.yaml).

**Expected outcome:** The robot picks each block from the stock area and places it into the assembled tower, layer by layer, pausing between steps.

---

### 4.5 Single Block Extract-to-Top

To extract a middle block and re-place it on top of the tower (e.g. block 5):

```bash
ros2 run motion_planning jenga_extract_middle_to_top_sequencer \
  --ros-args -p block_id:=block_05
```

The sequencer reads the block's current pose from the MoveIt planning scene (`/monitored_planning_scene`), computes the next free top slot, and runs: arm-ready → extract-middle → pick+place → arm-ready.

---

## 5. Subsystem Specifics

---

### Package: `jenga_interfaces`

**Purpose:** Pure interface package (CMake, no nodes) defining all custom ROS 2 actions and services. It is a build-time dependency for every other package in this subsystem.

#### Action Definitions

| Action | Goal | Result | Feedback |
|---|---|---|---|
| `JengaPickPlace` | `block_index` (uint32), `pick_pose` (PoseStamped), `place_pose` (PoseStamped) | `success` (bool), `message` (string), `error_code` (uint8) | `current_stage` (string), `progress_pct` (float32) |
| `JengaExtractMiddleBlock` | `block_index`, `block_pose`, `place_pose` | Same as above | Same as above |
| `JengaExtractSideBlock` | `block_index`, `block_pose`, `place_pose` | Same as above | Same as above |
| `JengaProbeBlock` | `block_index`, `block_pose` | success, message, error_code, `score` (float32) | Same as above |
| `JengaArmReady` | `target_state` (string — SRDF named state; empty = server default) | success, message, error_code | current_stage, progress_pct |

#### Service Definitions

| Service | Request | Response | Purpose |
|---|---|---|---|
| `ProtrudeJengaBlock` | `block_index` (uint32), `distance_m` (float64), `axis` (string) | `success` (bool), `message` (string) | Shift a block in the planning scene to simulate protrusion before extraction |

---

### Package: `mtc_jenga_servers`

**Purpose:** C++ package containing five ROS 2 action servers built on MoveIt Task Constructor. Each server implements a single manipulation primitive and exposes it as a named action. All four servers are started simultaneously by `motion_planning.launch.py planner:=mtc`.

#### Action Servers

| Executable | Action Name | Description |
|---|---|---|
| `mtc_pick_place_server` | `/jenga_pick_place` | Full pick-and-place: approach → grasp → lift → transport → lower → release |
| `mtc_extract_middle_block_server` | `/jenga_extract_middle_block` | Slide a middle-row block outward, then place at a specified pose |
| `mtc_extract_side_block_server` | `/jenga_extract_side_block` | Slide a side block out, then place at a specified pose |
| `mtc_probe_block_server` | `/jenga_probe_block` | Probe a block with a push/pull test; returns a stability `score` |
| `mtc_arm_ready_server` | `/jenga_arm_ready` | Move arm to a named SRDF state (e.g. home/standby) |

#### Key Parameters

Shared via [`config/mtc_velocity_scaling.yaml`](../src/mtc_jenga_servers/config/mtc_velocity_scaling.yaml):

| Parameter | Default | Description |
|---|---|---|
| `max_velocity_scaling_factor` | `0.3` | MTC trajectory velocity scaling (0.0–1.0) |
| `max_acceleration_scaling_factor` | `0.3` | MTC trajectory acceleration scaling |
| `arm_group` | `ur_onrobot_manipulator` | MoveIt planning group name for the arm |
| `hand_group` | `ur_onrobot_gripper` | MoveIt planning group name for the gripper |
| `hand_frame` | `gripper_tcp` | End-effector TCP link name |
| `ee_link` | `gripper_tcp` | Link used for Cartesian goal frames |

> `mtc_probe_block_server` uses a lower default of `0.2` for velocity and acceleration scaling.

#### Inputs & Outputs

- **Inputs:** Action goals (`PoseStamped` pick/place/block poses, `block_index`). Reads `/planning_scene` for collision objects.
- **Outputs:** Executes planned trajectories via MoveIt's `/execute_task_solution`. Returns `success`/`error_code` to the action client.

#### Standalone Launch Files

These are available for debugging individual servers but are not used in normal operation:

| Launch File | Starts |
|---|---|
| `mtc_server.launch.py` | `mtc_pick_place_server` only |
| `mtc_extract_servers.launch.py` | `mtc_extract_side_block_server` + `mtc_extract_middle_block_server` |
| `mtc_probe_server.launch.py` | `mtc_probe_block_server` only |

#### Known Limitations

- Do not send goals to two MTC servers concurrently — each server has its own `busy_` flag but they share `/execute_task_solution` via `move_group`. A second concurrent goal will be rejected.
- SRDF group names (`arm_group`, `hand_group`, `hand_frame`) **must** match your `ur_onrobot_moveit_config` SRDF exactly.

---

### Package: `motion_planning`

**Purpose:** Python package containing the high-level sequencers, planning scene management, exclusion zones, configuration, and operator GUI. This is the primary package for the current iteration of the subsystem.

#### Active Nodes

| Node | Entry Point | Purpose |
|---|---|---|
| `jenga_tower_mtc_sequencer` | `jenga_tower_mtc_sequencer:main` | Sends sequential `JengaPickPlace` goals to build a full Jenga tower from stock |
| `jenga_extract_middle_to_top_sequencer` | `jenga_extract_middle_to_top_sequencer:main` | arm-ready → extract-middle → pick+place to tower top; reads block pose from planning scene |
| `jenga_blocks_scene` | `jenga_blocks_scene:main` | Publishes Jenga block collision objects to MoveIt planning scene (stock or assembled tower layout) |
| `exclusion_zones_node` | `exclusion_zones_loader:main` | Loads exclusion zones (boxes/spheres) from YAML into the MoveIt planning scene |
| `robot_gui` | `robot_gui:main` | Operator GUI for manual control and monitoring |
| `mtc_action_client` | `mtc_action_client:main` | Thin smoke-test client for `JengaPickPlace` |

#### Legacy / Unused Nodes

> These nodes exist in the codebase from earlier development iterations. They are **not** started by the current launch configuration.

| Node | Description |
|---|---|
| `pose_goal_node` | MoveIt2 OMPL pose goals via `/goal_pose` topic |
| `rmrc_planning_node` | In-house Jacobian RMRC Cartesian planner (PyKDL + potential field repulsion) |
| `moveit_cartesian_node` | Cartesian straight-line planner with OMPL fallback |
| `kinematics_backends.py` | PyKDL / hybrid IK backends for RMRC |
| `rmrc_planner.py` | RMRC core algorithm |
| `moveit_planning.py` | MoveIt Python planning interface abstraction |
| `test_rmrc_pose` | Dev: publishes sample poses for RMRC smoke tests |
| `test_planner_pose` | Dev: poses for generic planner smoke tests |

#### Key Topics & Services

| Topic / Service | Type | Direction | Description |
|---|---|---|---|
| `/goal_pose` | `geometry_msgs/PoseStamped` | Sub | Incoming Cartesian goal (legacy planners) |
| `/planning_scene` | `moveit_msgs/PlanningScene` | Pub/Sub | MoveIt planning scene (collision objects) |
| `/monitored_planning_scene` | `moveit_msgs/PlanningScene` | Sub | Monitored scene — used by extract sequencer |
| `/add_exclusion_zone` | `std_msgs/String` | Sub | Add a named exclusion zone at runtime |
| `/remove_exclusion_zone` | `std_msgs/String` | Sub | Remove a named exclusion zone at runtime |
| `/execute_last_goal_pose` | `std_srvs/Trigger` | Service | Re-execute the last `/goal_pose` |
| `/set_jenga_blocks_tower` | `std_srvs/Trigger` | Service | Set all block collision objects to assembled tower poses |
| `/reset_jenga_blocks` | `std_srvs/Trigger` | Service | Reset block collision objects to stock poses |

#### Configuration Files

**[`config/jenga_tower_mtc_layout.yaml`](../src/motion_planning/config/jenga_tower_mtc_layout.yaml)**

Defines Jenga block stock and assembled tower geometry. Supports two modes:

- `layout: parametric` — auto-computes all 18 pick/place poses from stock and tower parameters.
- `layout: from_file` / `explicit` — reads a hand-crafted list of per-step `pick`/`place` poses.

Key fields under `parametric`:

```yaml
layout: parametric

parametric:
  stock:
    rows:
      - {x: 0.2175}   # first stock row (+x)
      - {x: -0.2075}  # second stock row (-x)
    y_centre: 0.297
    z: 0.0138
    step_along_y: 0.03583
    blocks_per_row: 9

  tower:
    base: {x: 0.005, y: 0.297, z: 0.0138}
    tower_yaw_deg: 45.0   # rotate entire tower footprint about +Z
    blocks_per_layer: 3
    layers: 6
    layer_dz: 0.0151      # height per layer (m)
    slot_dx: 0.0251       # block slot spacing within a layer (m)

  orientation_pick:  {x: 0.0, y: 0.0, z: 0.0,   w: 1.0}
  orientation_place: {x: 0.0, y: 0.0, z: 0.707,  w: 0.707}
```

**[`config/ur3e_workspace.yaml`](../src/motion_planning/config/ur3e_workspace.yaml)**

Defines workspace exclusion zones added to the MoveIt planning scene on startup. Geometry is in `base_link` frame (robot base on cabinet top = `z=0`).

```yaml
exclusion_zones:
  - type: box
    id: wheeled_cabinet
    frame_id: base_link
    position: [0.0, 0.20, -0.555]
    size: [0.71, 0.735, 1.05]

  - type: box
    id: platform
    frame_id: base_link
    position: [0.005, 0.297, 0.000]
    size: [0.500, 0.320, 0.0125]
```

Runtime management:

```bash
# Add/remove zones by ID without restarting
ros2 topic pub --once /add_exclusion_zone    std_msgs/msg/String "data: wheeled_cabinet"
ros2 topic pub --once /remove_exclusion_zone std_msgs/msg/String "data: wheeled_cabinet"
```

#### Launch Parameters — `motion_planning.launch.py`

| Parameter | Default | Description |
|---|---|---|
| `planner` | `rmrc` | Planning backend: `rmrc` \| `moveit` \| `moveit_cartesian` \| `mtc` |
| `mtc_server_mode` | `single_pose` | MTC server mode: `single_pose` \| `paired_pose` |
| `publish_world_to_base_tf` | `false` | Publish static `world→base_link` TF. Set `true` when the driver does not publish it. |
| `base_height` | `1.08` | Z offset (m) for `world→base_link` TF |
| `base_yaw` | `0.0` | Yaw (rad) for `world→base_link` TF |
| `exclusion_zones_file` | `config/ur3e_workspace.yaml` | Path to exclusion zones YAML |
| `add_floor_plane` | `false` | Add floor-plane collision slab at startup |
| `floor_z` | `0.0` | Z height of floor plane (m) |
| `joint_trajectory_action` | `/scaled_joint_trajectory_controller/...` | Trajectory action topic for e-stop node |
| `max_velocity_scaling_factor` | `0.3` | MTC velocity scaling (passed to `mtc_velocity_scaling.yaml`) |
| `max_acceleration_scaling_factor` | `0.3` | MTC acceleration scaling |

#### Sequencer Parameters — `jenga_tower_mtc_sequencer`

| Parameter | Default | Description |
|---|---|---|
| `layout_path` | *(package default)* | Path to `jenga_tower_mtc_layout.yaml`; omit to use package default |
| `pre_wait_sec` | `1.0` | Seconds to wait before first goal (allow servers to warm up) |
| `step_pause_sec` | `0.5` | Pause between consecutive pick-and-place steps |
| `per_goal_timeout_sec` | `600.0` | Timeout per MTC pick-and-place action (s) |
| `goal_frame` | `world` | TF frame for all goal poses |

#### How to Test the Subsystem Independently

**Prerequisites: `move_group` must be running**

```bash
# Terminal 1 — mock hardware
ros2 launch ur_onrobot_control start_robot.launch.py \
  use_fake_hardware:=true launch_rviz:=false

# Terminal 2 — MoveIt2
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 launch_rviz:=true launch_servo:=false
```

**Start only the MTC server stack**

```bash
ros2 launch motion_planning motion_planning.launch.py \
  planner:=mtc \
  publish_world_to_base_tf:=true \
  base_height:=0.0
```

**Verify action servers are up**

```bash
ros2 action list
# Expected output:
# /jenga_arm_ready
# /jenga_pick_place
# /jenga_extract_side_block
# /jenga_extract_middle_block
# /jenga_probe_block
```

**Smoke-test individual servers**

```bash
# Pick-and-place with default test poses
ros2 run motion_planning mtc_action_client

# Extract middle block (block 5)
ros2 run motion_planning test_mtc_extract_middle \
  --ros-args -p block_id:=block_05

# Extract middle block (protruded variant)
ros2 run motion_planning test_mtc_extract_middle_protruded \
  --ros-args -p block_id:=block_05

# Probe block 3
ros2 run motion_planning test_mtc_probe_block \
  --ros-args -p block_index:=3

# Manually set planning scene block poses
ros2 service call /set_jenga_blocks_tower std_srvs/srv/Trigger
ros2 service call /reset_jenga_blocks std_srvs/srv/Trigger
```

---

## 6. Troubleshooting & FAQs

### Common Issues

| Problem | Likely Cause | Fix |
|---|---|---|
| Action server not available after launch | `move_group` has not finished initialising | Wait 10–15 s; increase `motion_planning_delay_sec` in bringup launch |
| Goal rejected (`error_code: 4`) | Another MTC goal is already executing (`busy_` flag set) | Wait for the current action to finish; avoid concurrent goals across different servers |
| E-stop triggered / trajectory cancelled | E-stop node detected joint limit or safety violation | Home the robot, clear fault on teach pendant, re-run `jenga_arm_ready` action |
| `block_XX` not found in planning scene | `jenga_blocks_scene` not running, or wrong topic | Call `/reset_jenga_blocks`; check `planning_scene_topic` param |
| TF lookup failed: `world → base_link` | `publish_world_to_base_tf` not set, or wrong `base_height` | Set `publish_world_to_base_tf:=true` and correct `base_height` |
| MTC planner fails to find a solution | Collision object blocking path or bad IK seed | Check exclusion zone YAML; call `/set_jenga_blocks_tower` and verify poses in RViz |
| `No result wrapper` from action client | Action server crashed or timeout exceeded | Check server terminal for errors; increase `per_goal_timeout_sec` |
| Layout YAML not found | Workspace not sourced, or wrong `layout_path` param | Source the workspace; omit `layout_path` to use the package default |
| Gripper does not open/close | Mismatched SRDF gripper state names | Verify `hand_group` and `hand_frame` match `ur_onrobot_moveit_config` SRDF |
| Planning scene block poses wrong after extraction | Scene readback timed out; fell back to configured handoff pose | Increase `scene_timeout_sec`; ensure `/monitored_planning_scene` is publishing |

---

### FAQs

<details>
<summary><strong>Can I run in simulation without a real robot?</strong></summary>

Yes. Pass `use_fake_hardware:=true` to `start_robot.launch.py` and `publish_world_to_base_tf:=true` to `motion_planning.launch.py`. All action servers and sequencers work identically with mock hardware.

</details>

<details>
<summary><strong>How do I add or modify exclusion zones?</strong></summary>

Edit [`config/ur3e_workspace.yaml`](../src/motion_planning/config/ur3e_workspace.yaml). Each entry takes a `type` (`box` or `sphere`), `id`, `frame_id`, `position`, and `size`/`radius`. At runtime, use the `/add_exclusion_zone` and `/remove_exclusion_zone` topics (pass the zone `id` as a `std_msgs/String`).

</details>

<details>
<summary><strong>How do I change block positions for a different Jenga layout?</strong></summary>

Edit [`config/jenga_tower_mtc_layout.yaml`](../src/motion_planning/config/jenga_tower_mtc_layout.yaml). Switch between `layout: parametric` (auto-computed geometry) and `layout: from_file` (explicit per-step pick/place poses). Under `parametric`, adjust `tower.base`, `tower.layers`, `tower.tower_yaw_deg`, and `stock.rows` as needed.

</details>

<details>
<summary><strong>Why are there so many unused nodes in motion_planning?</strong></summary>

The package evolved through multiple design iterations — RMRC, raw MoveIt Cartesian, OMPL — before settling on the MTC server stack. Legacy nodes are retained for reference but are not launched by the default configuration.

</details>

<details>
<summary><strong>The sequencer is too fast and MTC is failing. What should I do?</strong></summary>

Increase `pre_wait_sec` (initial warm-up) and `step_pause_sec` (between steps) when running `jenga_tower_mtc_sequencer`. Lower `max_velocity_scaling_factor` in `mtc_velocity_scaling.yaml` if the robot moves too aggressively.

</details>

<details>
<summary><strong>What does error_code mean in action results?</strong></summary>

| Code | Meaning |
|---|---|
| `0` | Success |
| `1`–`3` | Planning / execution stage failures (see server logs) |
| `4` | E-stop triggered |
| `6`–`8` | `JengaArmReady` goal rejected / no result / failed |
| `16` | Block pose not found in planning scene |
| `17` | Layout YAML parse error |

</details>