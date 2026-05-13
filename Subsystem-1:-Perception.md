### Purpose

The eyes of the system, determines the location of the tower, the orientation of its layers as well as block level information such as colour, position and orientation.

### Key Topics, Services & Files

| Type | Name | Detail |
|---|---|---|
| **Files** | `play_live.py` | Runner file for live play |
| | `Play_bag.py` | Runner file for recorded bag file |
| **Published Topics** | `/ee_override_array` | `Int8MultiArray` - gripper state overrides |
| | `/selected_goal` | `String/JSON` - currently selected block target |
| **Subscribed Topics** | `/camera/camera/color/image_raw` | Live camera feed |
| | `/robot_state` | Robot status strings |
| | `/top_layer_state` | Parsed tower JSON data |
| **Services** | `/estop` | `std_srvs/srv/SetBool` - halts all arm movement |

### Inputs & Outputs

- **Inputs:** Camera frames, robot status strings, parsed tower JSON data
- **Outputs:** `/estop` service calls to halt the robot; published arrays for gripper state overrides

### Independent Testing
1. **Preperation** - Ensure the system is running as per "Running the System" on the Home page.
2. **End-Effector Override** - Click `"Override to closed/opened"` and observe the robot end-effector move in simulation or on the physical arm.
3. **Camera Feed** - Change something in the camera's field of view and confirm the live feed updates inside the GUI.
4. **Goal Selection** - Click a block button in the **Next Goal** section and verify the goal position description updates on the GUI.
5. **Software ESTOP** - Click the ESTOP button and confirm the Robot State reflects the stop and that arm movement has paused in simulation or real life.

---

### Known Limitations

- **Service Dependency:** The ESTOP button will report `"Service not available"` if the motion control node providing the `/estop` server is not running.
- **USB 3.0 Requirement:** High-resolution RealSense streams require a USB 3.0 connection to avoid frame drop timeouts.