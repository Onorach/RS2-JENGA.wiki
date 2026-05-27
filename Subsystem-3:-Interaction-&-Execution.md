<h3>Purpose</h3>
<p>Acts as the central command hub for the operator to monitor robot status, visualise the Jenga tower state, select pick-and-place targets, and trigger emergency stops.</p>
<h3>Key Topics, Services &amp; Files</h3>

Type | Name | Detail
-- | -- | --
Files | GUI.py | Main interface
  | realsense_gui_node | ROS2 node backing the GUI
Custom Messages | jenga_interfaces.msg.JengaBlockStates | Block state message type consumed from /jenga/block_states
Published Topics | /ee_override_array | Int8MultiArray - gripper state overrides ([Close, Open, Release])
  | /selected_goal | Int8MultiArray - 2×3 matrix encoding pick and place coordinates: [[pick_layer, pick_pos, pick_block_id], [place_layer, place_pos, 0]]
Subscribed Topics | /camera/camera/color/image_raw | Live camera feed
  | /robot_state | Robot status strings
  | /jenga/block_states | JengaBlockStates - full tower block state including layer, position, colour, and ID
Services | /estop | std_srvs/srv/SetBool - halts all arm movement


<h3>Inputs &amp; Outputs</h3>
<ul>
<li><strong>Inputs:</strong> Camera frames, robot status strings, full tower block states (<code>JengaBlockStates</code>) including block ID, colour, layer, and position (0-indexed 0–2)</li>
<li><strong>Outputs:</strong> <code>/estop</code> service calls to halt/resume the robot; <code>Int8MultiArray</code> published to <code>/ee_override_array</code> for gripper overrides; <code>Int8MultiArray</code> published to <code>/selected_goal</code> encoding the full pick-and-place goal matrix</li>
</ul>
<h3>Architecture Overview</h3>
<p>The GUI is split across three classes:</p>
<ul>
<li><strong><code>JengaTowerModel</code></strong> — Thread-safe data model. Stores block state as a <code>(layer, position) → {id, colour}</code> dict and calculates the valid placement layer dynamically (topmost incomplete layer).</li>
<li><strong><code>RealSenseCameraNode</code></strong> — ROS2 communication hub. Handles all subscriptions, publishers, and service calls. Uses change-detection caching to limit terminal log noise.</li>
<li><strong><code>JengaInterfaceApp</code></strong> — Tkinter GUI and two-step pick-and-place state machine (<code>WAITING_PICK</code> → <code>WAITING_PLACE</code>). Refreshes at ~30 ms intervals via <code>root.after</code>.</li>
</ul>
<h3>Independent Testing</h3>
<ol>
<li><strong>Preparation</strong> - Ensure the system is running as per "Running the System" on the Home page.</li>
<li><strong>Gripper Override</strong> - Click <code>"Close"</code>, <code>"Open"</code>, or <code>"Release"</code> in the <strong>Gripper Overrides</strong> section and observe the robot end-effector respond in simulation or on the physical arm.</li>
<li><strong>Camera Feed</strong> - Change something in the camera's field of view and confirm the live feed updates inside the GUI.</li>
<li><strong>Goal Selection</strong> - Click an occupied block button in the <strong>Next Goal</strong> grid (Step 1: Pick). Then click an empty slot on the highlighted placement layer (Step 2: Place). Verify the status label updates through both steps and that a goal matrix is published.</li>
<li><strong>Software ESTOP</strong> - Click the ESTOP button and confirm it turns red with <code>"ESTOP TRIPPED"</code>. Verify arm movement pauses in simulation or real life. Click again to disengage and confirm the button returns to green with <code>"SYSTEM ENGAGED"</code>.</li>
<li><strong>RViz Simulation</strong> - Click <code>"Launch RViz Simulation"</code> and confirm an external RViz window opens sourced from <code>~/ros2_ws/src/RS2-JENGA/install/setup.bash</code>.</li>
</ol>
<hr>
<h3>Known Limitations</h3>
<ul>
<li><strong>Service Dependency:</strong> The ESTOP button will report <code>"Service not available"</code> if the motion control node providing the <code>/estop</code> server is not running.</li>
<li><strong>USB 3.0 Requirement:</strong> High-resolution RealSense streams require a USB 3.0 connection to avoid frame drop timeouts.</li>
<li><strong>Layer 6 (TOP) is virtual:</strong> Layer 6 in the goal grid is not reported by perception — it is inferred by the GUI's transit tracking logic. A block appears on Layer 6 only after it disappears from <code>/jenga/block_states</code> (i.e. has been lifted), and is removed once perception reports it again at its new position.</li>
<li><strong>Workspace Path Hardcoded:</strong> The RViz launcher assumes the workspace is at <code>~/ros2_ws/src/RS2-JENGA/</code>. Update <code>ws_setup</code> in <code>launch_rviz_simulation()</code> if the workspace is located elsewhere.</li>
</ul>
<h3>Troubleshooting</h3>
<p><strong>Sequence size exceeds remaining buffer:</strong></p>
<p><strong>Shutdown GUI</strong>
Press the × in the top right corner of the GUI Panel.</p>
<p><strong>Option 1</strong>
Restrict to localhost</p>
<pre><code class="language-bash">export ROS_LOCALHOST_ONLY=1
python3 src/interaction_execution/GUI.py
</code></pre>
<p><strong>Option 2</strong>
Turn off Internet Connection
Select your internet connection and turn off any internet connection.</p></body></html>