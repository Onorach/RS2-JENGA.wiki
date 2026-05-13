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
| **Published Topics** | `/top_layer_state` | JSON Top layer block state (orientation and colour) |
| **Subscribed Topics** | `/camera/camera/color/image_raw` | Live RGB camera stream |
| | `/camera/camera/aligned_depth_to_color/image_raw` | Live aligned depth image |
| **Services** | (none) | no current services |

### Inputs & Outputs

- **Inputs:** RGB frames + aligned depth frames from RealSense topics
- **Outputs:** `/top_layer_state` JSON state messages

### Independent Testing
1. **Preperation** - Start the system from the project run instructions, or prepare a valid .bag recording.
2. **Live Mode** - Run `python3 src/perception/play_live.py` and verify runtime windows appear and update continuously.
3. **Tower analysis** - Ensure that `TOWER_ANALYSIS = True` in the config file and verify that the terminal printed tower depth and offset are correct using a ruler.
5. **Tower Structure** - Ensure that `BLOCK_ANALYSIS = True` in the config file and check that either the terminal output or the "layer analysis" window are correct.
6. **Topic Check** Confirm /top_layer_state publishes valid JSON while the tower is visible.
7. **Block analysis** - Verify that the terminal printed block depths and offsets are correct using a ruler.


---

### Known Limitations

- **Service Dependency:** The ESTOP button will report `"Service not available"` if the motion control node providing the `/estop` server is not running.
- **USB 3.0 Requirement:** High-resolution RealSense streams require a USB 3.0 connection to avoid frame drop timeouts.