### Purpose

The eyes of the system, determines the location of the tower, the orientation of its layers, as well as block level information such as colour, position and orientation.

### Key Topics, Services & Files

| Type | Name | Detail |
|---|---|---|
| **Files** | `play_live.py` | Runner file for live play |
| | `Play_bag.py` | Runner file for recorded bag file |
| | `play_runtime.py` | The main interface and loop |
| | `perception_config.py` | Easily accesible config variables |
| | `tower_mask.py` | Creates a mask over teh tower pixels |
| | `tower_analysis.py` | Tower depth and lateral offset  |
| | `colour_identification.py` | Classifies pixels depedning on HSV masks |
| | `grid_generation.py` | Edge/line detection, intersection finding, and cell generation |
| | `box_percentages.py` | Per-cell colour percentage computation |
| | `layer_analysis.py` | Layer orientation + block presence, colour and pose |
| **Published Topics** | `/top_layer_state` | Top layer block state (orientation and colour) |
| **Subscribed Topics** | `/camera/camera/color/image_raw` | Live RGB camera stream |
| | `//camera/camera/aligned_depth_to_color/image_raw` | Live aligned depth image |
| **Services** | (none) | no current services |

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