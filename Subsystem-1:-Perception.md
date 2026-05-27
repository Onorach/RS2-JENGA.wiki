### Purpose

The eyes of the system, detecting and tracking the Jenga tower through colour and depth images. The Perception subsystem determines the location of the tower, the orientation of its layers, as well as block-level information such as colour, block_id, centroid and pose in the global frame. This subsystem is also capable of detecting whether probing a block will make the tower topple.

### Key Topics, Services & Files

| Type | Name | Detail |
|---|---|---|
| **Files** | `play_live.py` | Runner file for live play |
| | `Play_bag.py` | Runner file for recorded bag file |
| | `play_runtime.py` | The main interface and loop |
| | `perception_config.py` | Easily accesible config variables |
| | `tower_mask.py` | Creates a mask over the tower pixels |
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
1. **Preperation** - Start the system from the project run instructions.
2. **Live Mode** - Run `python3 src/perception/play_live.py` and verify runtime windows appear and update continuously.
3. **Tower analysis** - Ensure that `TOWER_ANALYSIS = True` in the config file and verify that the terminal printed tower depth and offset are correct using a ruler.
5. **Tower Structure** - Ensure that `BLOCK_ANALYSIS = True` in the config file and check that either the terminal output or the "layer analysis" window are correct.
6. **Topic Check** Confirm /top_layer_state publishes valid JSON while the tower is visible.
7. **Block analysis** - Verify that the terminal printed block depths and offsets are correct using a ruler.

### Configuration Settings

There are many settings in perception_config.py; most of them have been solidified, however, some may require changing

- **TOWER_ANALYSIS/BLOCK_ANALYSIS:** These are toggles for enabling the tower analysis or block analysis parts of the code, or both!
- **SEARCH_AREA:** Defines the search area of the camera's feed. The values are: (centre_x, centre_y, percentage_width, percentage_height).
- **HSV_RANGES:** This defines the HSV masks for the identification of each colour and may have to be edited in a new environment.
- **TOWER_MASK_SAT_MIN:** Defines the minimum saturation a pixel must have to be added to the tower mask.
- **TOWER_MASK_BRIGHTNESS_MIN:** Defines the minimum brightness a pixel must have to be added to the tower mask.

The rest of the value shouldn't need to be edited, but we've added comments to help if they do.

---

### Known Limitations

- **Environment Setup:** Certain environmental factors will affect the functionality of the subsystem. A low saturation and brightness background is required, such as black paper. A low light must be shone on one side of the tower to create a shadow across the centre line without overexposing the image. A low saturation ground is also recommended; however can be fixed with tuning.
- **Tower centring:** After starting the code in a new environment for the first time, the tower may not be perfectly in the search area. Use the "Live + grid" window to observe this and change the `SEARCH_AREA` config to adjust.
- **Colour Tuning:** Also, in a new environment, the values for the tower mask and block HSV ranges may be a little off. Try to edit these and relaunch the code, looking at "Tower finder" and Colour mask" windows to fine tune.