<h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">Subsystem 2: Motion Planning &amp; Control</h1>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Subsystem owner:</strong> Motion Planning &amp; Control
<strong>Packages:</strong> <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#package-motion_planning"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">motion_planning</code></a> · <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#package-jenga_interfaces"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">jenga_interfaces</code></a> · <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#package-mtc_jenga_servers"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">mtc_jenga_servers</code></a>
<strong>Robot:</strong> UR3e + OnRobot RG2 · <strong>Middleware:</strong> ROS 2 Humble · <strong>Planner:</strong> MoveIt2 + MoveIt Task Constructor</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Table of Contents</h2>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#1-project-overview">Project Overview</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#2-dependencies">Dependencies</a>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#21-hardware">Hardware</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#22-software">Software</a></li>
</ul>
</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#3-installation">Installation</a>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#31-hardware-setup">Hardware Setup</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#32-software-installation">Software Installation</a></li>
</ul>
</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#4-running-the-system">Running the System</a>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#41-three-terminal-method">Three-Terminal Method</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#42-one-command-bringup-recommended">One-Command Bringup</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#43-real-robot-startup-procedure-teach-pendant">Real Robot Startup Procedure</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#44-running-the-full-jenga-tower-sequence">Running the Full Tower Sequence</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#45-single-block-extract-to-top">Single Block Extract-to-Top</a></li>
</ul>
</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#5-subsystem-specifics">Subsystem Specifics</a>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#package-jenga_interfaces">Package: jenga_interfaces</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#package-mtc_jenga_servers">Package: mtc_jenga_servers</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#package-motion_planning">Package: motion_planning</a></li>
</ul>
</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#6-troubleshooting--faqs">Troubleshooting &amp; FAQs</a></li>
</ol>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">1. Project Overview</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">RS2-JENGA is a ROS 2 workspace for controlling a UR3e robot arm to autonomously play the Jenga block-stacking game. It supports Gazebo simulation and real hardware, with motion planning via MoveIt2 / MoveIt Task Constructor (MTC).</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Subsystem Map</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
Package | Language | Role | Status
-- | -- | -- | --
motion_planning | Python | High-level sequencers, planning scene, exclusion zones, GUI | Active
jenga_interfaces | CMake | Custom ROS 2 action & service message definitions | Active
mtc_jenga_servers | C++ | MTC action servers (pick/place, extract, probe, arm-ready) | Active
ur3e_controller | Python | Legacy joint-trajectory control & sim launch files | ⚠️ Not used in current iteration
perception | Python | Camera-based block detection and tower analysis | Other team
interaction_perception | Python | High-level GUI coordinating perception and planning | Other team

</div>
&lt;/details&gt;Motion Planning & Control

Subsystem owner: Motion Planning & Control
Packages: [motion_planning](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#package-motion_planning) · [jenga_interfaces](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#package-jenga_interfaces) · [mtc_jenga_servers](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#package-mtc_jenga_servers)
Robot: UR3e + OnRobot RG2 · Middleware: ROS 2 Humble · Planner: MoveIt2 + MoveIt Task Constructor


Table of Contents

[Project Overview](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#1-project-overview)
[Dependencies](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#2-dependencies)

[Hardware](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#21-hardware)
[Software](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#22-software)


[Installation](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#3-installation)

[Hardware Setup](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#31-hardware-setup)
[Software Installation](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#32-software-installation)


[Running the System](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#4-running-the-system)

[Three-Terminal Method](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#41-three-terminal-method)
[One-Command Bringup](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#42-one-command-bringup-recommended)
[Real Robot Startup Procedure](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#43-real-robot-startup-procedure-teach-pendant)
[Running the Full Tower Sequence](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#44-running-the-full-jenga-tower-sequence)
[Single Block Extract-to-Top](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#45-single-block-extract-to-top)


[Subsystem Specifics](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#5-subsystem-specifics)

[Package: jenga_interfaces](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#package-jenga_interfaces)
[Package: mtc_jenga_servers](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#package-mtc_jenga_servers)
[Package: motion_planning](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#package-motion_planning)


[Troubleshooting & FAQs](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#6-troubleshooting--faqs)


1. Project Overview
RS2-JENGA is a ROS 2 workspace for controlling a UR3e robot arm to autonomously play the Jenga block-stacking game. It supports Gazebo simulation and real hardware, with motion planning via MoveIt2 / MoveIt Task Constructor (MTC).
Subsystem Map
PackageLanguageRoleStatusmotion_planningPythonHigh-level sequencers, planning scene, exclusion zones, GUIActivejenga_interfacesCMakeCustom ROS 2 action & service message definitionsActivemtc_jenga_serversC++MTC action servers (pick/place, extract, probe, arm-ready)Activeur3e_controllerPythonLegacy joint-trajectory control & sim launch files⚠️ Not used in current iterationperceptionPythonCamera-based block detection and tower analysisOther teaminteraction_perceptionPythonHigh-level GUI coordinating perception and planningOther team

2. Dependencies
2.1 Hardware
ComponentModelNotesRobot ArmUniversal Robots UR3e6-DOF collaborative armGripperOnRobot RG22-finger adaptive gripper, connected via URCapComputeUbuntu 22.04 laptop/desktopEthernet-connected to robotCameraRGB cameraUsed by perception subsystemNetworkGigabit EthernetDefault robot IP: 192.168.56.101
2.2 Software
DependencyVersionPurposeUbuntu22.04 LTS (Jammy)OSROS 2Humble HawksbillMiddlewareMoveIt2Humble releaseMotion planning frameworkMoveIt Task Constructormoveit_task_constructor (Humble)Task-level manipulation planningur_onrobot_controlCustom (same workspace)UR3e + RG2 driver & hardware interfaceur_onrobot_moveit_configCustom (same workspace)SRDF / kinematics config for MoveIt2ur_robot_driverHumbleUniversal Robots ROS 2 driverur_descriptionHumbleUR3e URDF/xacro modelsPython3.10+motion_planning package runtimepython3-pykdlapt (Humble)Kinematics for legacy RMRC plannerkdl_parser_pyapt (Humble)URDF-to-KDL tree parserurdf_parser_pyapt / pipURDF parsingnumpy≥ 1.21Numerical routinespython3-yamlsystemYAML config loadingtf2_geometry_msgsHumbleTF2 pose transforms in Python

3. Installation
3.1 Hardware Setup

Mounting: Mount the UR3e on a stable surface and record its height above the world frame. This becomes base_height in the launch arguments (default 0.0 — adjust if the robot is elevated).
Gripper: Attach the OnRobot RG2 and install the OnRobot URCap on the teach pendant.
Network: Connect the laptop and UR3e to the same subnet. The default robot IP is 192.168.56.101; update launch arguments if different.
Workspace: Place the Jenga tower and block stock within the workspace boundaries defined in ur3e_workspace.yaml.

3.2 Software Installation
Step 1 — Install ROS 2 Humble
Follow the [official Ubuntu install guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html), then:
bashecho "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
Step 2 — Install MoveIt2 and MTC
bashsudo apt install -y \
  ros-humble-moveit \
  ros-humble-moveit-task-constructor-core \
  ros-humble-moveit-task-constructor-msgs
Step 3 — Clone the workspace
bashmkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/Onorach/RS2-JENGA.git .

# Also clone ur_onrobot_control and ur_onrobot_moveit_config into src/
# (obtain from your team's repository)
Step 4 — Install Python and system dependencies
bashsudo apt install -y \
  python3-pykdl python3-yaml python3-numpy \
  ros-humble-kdl-parser-py \
  ros-humble-urdf-parser-py \
  ros-humble-tf2-geometry-msgs \
  ros-humble-ur-robot-driver
Step 5 — Install ROS dependencies
bashcd ~/ros2_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y
Step 6 — Build
Build in dependency order:
bashcd ~/ros2_ws
source /opt/ros/humble/setup.bash

colcon build --packages-select \
  jenga_interfaces \
  mtc_jenga_servers \
  motion_planning \
  ur_onrobot_control \
  ur_onrobot_moveit_config

source install/setup.bash

Tip: Add source ~/ros2_ws/install/setup.bash to ~/.bashrc so you don't have to source it each session.


4. Running the System
4.1 Three-Terminal Method
Terminal 1 — Robot driver
Real hardware (complete [Section 4.3](https://github.com/Onorach/RS2-JENGA/wiki/Subsystem-2%3A-Motion-Planning-%26-Control/_edit#43-real-robot-startup-procedure-teach-pendant) first):
bashros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  robot_ip:=192.168.56.101 \
  use_fake_hardware:=false \
  launch_rviz:=false
Simulation / mock hardware:
bashros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  use_fake_hardware:=true \
  launch_rviz:=false
Terminal 2 — MoveIt2 (move_group + RViz)
bashsource ~/ros2_ws/install/setup.bash
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 \
  launch_rviz:=true \
  launch_servo:=false
Wait for You can start planning now! in the terminal before proceeding.
Terminal 3 — Motion planning stack (MTC servers + exclusion zones + e-stop)
bashsource ~/ros2_ws/install/setup.bash
ros2 launch motion_planning motion_planning.launch.py \
  planner:=mtc \
  mtc_server_mode:=single_pose \
  joint_trajectory_action:=/scaled_joint_trajectory_controller/follow_joint_trajectory \
  publish_world_to_base_tf:=true \
  base_height:=0.0 \
  base_yaw:=0.0

4.2 One-Command Bringup (Recommended)
After configuring the hardware parameters in ur_onrobot_mtc_bringup.launch.py:
bashsource ~/ros2_ws/install/setup.bash
ros2 launch motion_planning ur_onrobot_mtc_bringup.launch.py
Key arguments to set: use_fake_hardware, robot_ip, base_height, base_yaw, motion_planning_delay_sec.

4.3 Real Robot Startup Procedure (Teach Pendant)

Press the red power button (bottom-left). If first time, confirm the configuration.
Press On, then Start once available.
Press Exit to leave the startup screen.
Navigate to Installation → URCaps → External Control. Enter the laptop IP.
Navigate to Program → URCaps → press External Control once.
Press Play on the program screen.

Shutdown procedure:

Press the green button (normal mode).
Press the red Off button.
Power off the tablet; choose Do not save if prompted.


4.4 Running the Full Jenga Tower Sequence
Once all three terminals are running, start the 18-step pick-and-place sequence (6 layers × 3 blocks):
bashros2 run motion_planning jenga_tower_mtc_sequencer \
  --ros-args -p pre_wait_sec:=8.0
Block positions are read from config/jenga_tower_mtc_layout.yaml.
Expected outcome: The robot picks each block from the stock area and places it into the assembled tower, layer by layer, pausing between steps.

4.5 Single Block Extract-to-Top
To extract a middle block and re-place it on top of the tower (e.g. block 5):
bashros2 run motion_planning jenga_extract_middle_to_top_sequencer \
  --ros-args -p block_id:=block_05
The sequencer reads the block's current pose from the MoveIt planning scene (/monitored_planning_scene), computes the next free top slot, and runs: arm-ready → extract-middle → pick+place → arm-ready.

5. Subsystem Specifics

Package: jenga_interfaces
Purpose: Pure interface package (CMake, no nodes) defining all custom ROS 2 actions and services. It is a build-time dependency for every other package in this subsystem.
Action Definitions
ActionGoalResultFeedbackJengaPickPlaceblock_index (uint32), pick_pose (PoseStamped), place_pose (PoseStamped)success (bool), message (string), error_code (uint8)current_stage (string), progress_pct (float32)JengaExtractMiddleBlockblock_index, block_pose, place_poseSame as aboveSame as aboveJengaExtractSideBlockblock_index, block_pose, place_poseSame as aboveSame as aboveJengaProbeBlockblock_index, block_posesuccess, message, error_code, score (float32)Same as aboveJengaArmReadytarget_state (string — SRDF named state; empty = server default)success, message, error_codecurrent_stage, progress_pct
Service Definitions
ServiceRequestResponsePurposeProtrudeJengaBlockblock_index (uint32), distance_m (float64), axis (string)success (bool), message (string)Shift a block in the planning scene to simulate protrusion before extraction

Package: mtc_jenga_servers
Purpose: C++ package containing five ROS 2 action servers built on MoveIt Task Constructor. Each server implements a single manipulation primitive and exposes it as a named action. All four servers are started simultaneously by motion_planning.launch.py planner:=mtc.
Action Servers
ExecutableAction NameDescriptionmtc_pick_place_server/jenga_pick_placeFull pick-and-place: approach → grasp → lift → transport → lower → releasemtc_extract_middle_block_server/jenga_extract_middle_blockSlide a middle-row block outward, then place at a specified posemtc_extract_side_block_server/jenga_extract_side_blockSlide a side block out, then place at a specified posemtc_probe_block_server/jenga_probe_blockProbe a block with a push/pull test; returns a stability scoremtc_arm_ready_server/jenga_arm_readyMove arm to a named SRDF state (e.g. home/standby)
Key Parameters
Shared via config/mtc_velocity_scaling.yaml:
ParameterDefaultDescriptionmax_velocity_scaling_factor0.3MTC trajectory velocity scaling (0.0–1.0)max_acceleration_scaling_factor0.3MTC trajectory acceleration scalingarm_groupur_onrobot_manipulatorMoveIt planning group name for the armhand_groupur_onrobot_gripperMoveIt planning group name for the gripperhand_framegripper_tcpEnd-effector TCP link nameee_linkgripper_tcpLink used for Cartesian goal frames

mtc_probe_block_server uses a lower default of 0.2 for velocity and acceleration scaling.

Inputs & Outputs

Inputs: Action goals (PoseStamped pick/place/block poses, block_index). Reads /planning_scene for collision objects.
Outputs: Executes planned trajectories via MoveIt's /execute_task_solution. Returns success/error_code to the action client.

Standalone Launch Files
These are available for debugging individual servers but are not used in normal operation:
Launch FileStartsmtc_server.launch.pymtc_pick_place_server onlymtc_extract_servers.launch.pymtc_extract_side_block_server + mtc_extract_middle_block_servermtc_probe_server.launch.pymtc_probe_block_server only
Known Limitations

Do not send goals to two MTC servers concurrently — each server has its own busy_ flag but they share /execute_task_solution via move_group. A second concurrent goal will be rejected.
SRDF group names (arm_group, hand_group, hand_frame) must match your ur_onrobot_moveit_config SRDF exactly.


Package: motion_planning
Purpose: Python package containing the high-level sequencers, planning scene management, exclusion zones, configuration, and operator GUI. This is the primary package for the current iteration of the subsystem.
Active Nodes
NodeEntry PointPurposejenga_tower_mtc_sequencerjenga_tower_mtc_sequencer:mainSends sequential JengaPickPlace goals to build a full Jenga tower from stockjenga_extract_middle_to_top_sequencerjenga_extract_middle_to_top_sequencer:mainarm-ready → extract-middle → pick+place to tower top; reads block pose from planning scenejenga_blocks_scenejenga_blocks_scene:mainPublishes Jenga block collision objects to MoveIt planning scene (stock or assembled tower layout)exclusion_zones_nodeexclusion_zones_loader:mainLoads exclusion zones (boxes/spheres) from YAML into the MoveIt planning scenerobot_guirobot_gui:mainOperator GUI for manual control and monitoringmtc_action_clientmtc_action_client:mainThin smoke-test client for JengaPickPlace
Legacy / Unused Nodes

These nodes exist in the codebase from earlier development iterations. They are not started by the current launch configuration.

NodeDescriptionpose_goal_nodeMoveIt2 OMPL pose goals via /goal_pose topicrmrc_planning_nodeIn-house Jacobian RMRC Cartesian planner (PyKDL + potential field repulsion)moveit_cartesian_nodeCartesian straight-line planner with OMPL fallbackkinematics_backends.pyPyKDL / hybrid IK backends for RMRCrmrc_planner.pyRMRC core algorithmmoveit_planning.pyMoveIt Python planning interface abstractiontest_rmrc_poseDev: publishes sample poses for RMRC smoke teststest_planner_poseDev: poses for generic planner smoke tests
Key Topics & Services
Topic / ServiceTypeDirectionDescription/goal_posegeometry_msgs/PoseStampedSubIncoming Cartesian goal (legacy planners)/planning_scenemoveit_msgs/PlanningScenePub/SubMoveIt planning scene (collision objects)/monitored_planning_scenemoveit_msgs/PlanningSceneSubMonitored scene — used by extract sequencer/add_exclusion_zonestd_msgs/StringSubAdd a named exclusion zone at runtime/remove_exclusion_zonestd_msgs/StringSubRemove a named exclusion zone at runtime/execute_last_goal_posestd_srvs/TriggerServiceRe-execute the last /goal_pose/set_jenga_blocks_towerstd_srvs/TriggerServiceSet all block collision objects to assembled tower poses/reset_jenga_blocksstd_srvs/TriggerServiceReset block collision objects to stock poses
Configuration Files
config/jenga_tower_mtc_layout.yaml
Defines Jenga block stock and assembled tower geometry. Supports two modes:

layout: parametric — auto-computes all 18 pick/place poses from stock and tower parameters.
layout: from_file / explicit — reads a hand-crafted list of per-step pick/place poses.

Key fields under parametric:
yamllayout: parametric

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
config/ur3e_workspace.yaml
Defines workspace exclusion zones added to the MoveIt planning scene on startup. Geometry is in base_link frame (robot base on cabinet top = z=0).
yamlexclusion_zones:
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
Runtime management:
bash# Add/remove zones by ID without restarting
ros2 topic pub --once /add_exclusion_zone    std_msgs/msg/String "data: wheeled_cabinet"
ros2 topic pub --once /remove_exclusion_zone std_msgs/msg/String "data: wheeled_cabinet"
Launch Parameters — motion_planning.launch.py
ParameterDefaultDescriptionplannerrmrcPlanning backend: rmrc | moveit | moveit_cartesian | mtcmtc_server_modesingle_poseMTC server mode: single_pose | paired_posepublish_world_to_base_tffalsePublish static world→base_link TF. Set true when the driver does not publish it.base_height1.08Z offset (m) for world→base_link TFbase_yaw0.0Yaw (rad) for world→base_link TFexclusion_zones_fileconfig/ur3e_workspace.yamlPath to exclusion zones YAMLadd_floor_planefalseAdd floor-plane collision slab at startupfloor_z0.0Z height of floor plane (m)joint_trajectory_action/scaled_joint_trajectory_controller/...Trajectory action topic for e-stop nodemax_velocity_scaling_factor0.3MTC velocity scaling (passed to mtc_velocity_scaling.yaml)max_acceleration_scaling_factor0.3MTC acceleration scaling
Sequencer Parameters — jenga_tower_mtc_sequencer
ParameterDefaultDescriptionlayout_path(package default)Path to jenga_tower_mtc_layout.yaml; omit to use package defaultpre_wait_sec1.0Seconds to wait before first goal (allow servers to warm up)step_pause_sec0.5Pause between consecutive pick-and-place stepsper_goal_timeout_sec600.0Timeout per MTC pick-and-place action (s)goal_frameworldTF frame for all goal poses
How to Test the Subsystem Independently
Prerequisites: move_group must be running
bash# Terminal 1 — mock hardware
ros2 launch ur_onrobot_control start_robot.launch.py \
  use_fake_hardware:=true launch_rviz:=false

# Terminal 2 — MoveIt2
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e onrobot_type:=rg2 launch_rviz:=true launch_servo:=false
Start only the MTC server stack
bashros2 launch motion_planning motion_planning.launch.py \
  planner:=mtc \
  publish_world_to_base_tf:=true \
  base_height:=0.0
Verify action servers are up
bashros2 action list
# Expected output:
# /jenga_arm_ready
# /jenga_pick_place
# /jenga_extract_side_block
# /jenga_extract_middle_block
# /jenga_probe_block
Smoke-test individual servers
bash# Pick-and-place with default test poses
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

6. Troubleshooting & FAQs
Common Issues
ProblemLikely CauseFixAction server not available after launchmove_group has not finished initialisingWait 10–15 s; increase motion_planning_delay_sec in bringup launchGoal rejected (error_code: 4)Another MTC goal is already executing (busy_ flag set)Wait for the current action to finish; avoid concurrent goals across different serversE-stop triggered / trajectory cancelledE-stop node detected joint limit or safety violationHome the robot, clear fault on teach pendant, re-run jenga_arm_ready actionblock_XX not found in planning scenejenga_blocks_scene not running, or wrong topicCall /reset_jenga_blocks; check planning_scene_topic paramTF lookup failed: world → base_linkpublish_world_to_base_tf not set, or wrong base_heightSet publish_world_to_base_tf:=true and correct base_heightMTC planner fails to find a solutionCollision object blocking path or bad IK seedCheck exclusion zone YAML; call /set_jenga_blocks_tower and verify poses in RVizNo result wrapper from action clientAction server crashed or timeout exceededCheck server terminal for errors; increase per_goal_timeout_secLayout YAML not foundWorkspace not sourced, or wrong layout_path paramSource the workspace; omit layout_path to use the package defaultGripper does not open/closeMismatched SRDF gripper state namesVerify hand_group and hand_frame match ur_onrobot_moveit_config SRDFPlanning scene block poses wrong after extractionScene readback timed out; fell back to configured handoff poseIncrease scene_timeout_sec; ensure /monitored_planning_scene is publishing

FAQs
<details>
<summary><strong>Can I run in simulation without a real robot?</strong></summary>
Yes. Pass use_fake_hardware:=true to start_robot.launch.py and publish_world_to_base_tf:=true to motion_planning.launch.py. All action servers and sequencers work identically with mock hardware.
</details>
<details>
<summary><strong>How do I add or modify exclusion zones?</strong></summary>
Edit config/ur3e_workspace.yaml. Each entry takes a type (box or sphere), id, frame_id, position, and size/radius. At runtime, use the /add_exclusion_zone and /remove_exclusion_zone topics (pass the zone id as a std_msgs/String).
</details>
<details>
<summary><strong>How do I change block positions for a different Jenga layout?</strong></summary>
Edit config/jenga_tower_mtc_layout.yaml. Switch between layout: parametric (auto-computed geometry) and layout: from_file (explicit per-step pick/place poses). Under parametric, adjust tower.base, tower.layers, tower.tower_yaw_deg, and stock.rows as needed.
</details>
<details>
<summary><strong>Why are there so many unused nodes in motion_planning?</strong></summary>
The package evolved through multiple design iterations — RMRC, raw MoveIt Cartesian, OMPL — before settling on the MTC server stack. Legacy nodes are retained for reference but are not launched by the default configuration.
</details>
<details>
<summary><strong>The sequencer is too fast and MTC is failing. What should I do?</strong></summary>
Increase pre_wait_sec (initial warm-up) and step_pause_sec (between steps) when running jenga_tower_mtc_sequencer. Lower max_velocity_scaling_factor in mtc_velocity_scaling.yaml if the robot moves too aggressively.
</details>
<details>
<summary><strong>What does error_code mean in action results?</strong></summary>
CodeMeaning0Success1–3Planning / execution stage failures (see server logs)4E-stop triggered6–8JengaArmReady goal rejected / no result / failed16Block pose not found in planning scene17Layout YAML parse error
</details>