# Autonomous Warehouse Management Vehicle (NXP AIM 2025)

A ROS 2 package that drives the [NXP MR-B3RB](https://nxp.gitbook.io/mr-b3rb) rover through a warehouse on its own.
The rover maps the space, finds the shelves, identifies the objects on them and reads their QR codes.
It was built for the NXP AIM India 2025 warehouse challenge and extends
[NXP's starter template](https://github.com/NXPHoverGames/NXP_AIM_INDIA_2025).

## How it works

1. **Explore:** picks frontiers (edges between known and unknown space) on the global costmap and drives to them with Nav2.
2. **Find shelves:** groups occupied map cells into clusters and uses PCA to keep those that match a shelf's size (about 1.35 m x 0.5 m).
3. **Choose a shelf:** follows the starting angle to the first shelf, then the angle in each QR code to the next.
4. **Identify objects:** views the shelf from two distances and keeps the best YOLOv5 result. A shelf holds six objects, so it moves on once it sees six.
5. **Read the QR code:** drives to the side of the shelf and decodes the code with OpenCV.
6. **Publish:** sends the objects and QR code to `/shelf_data`, which opens the next shelf's curtain.

QR codes look like `2_116.6_HKq3wvCg8DGyflz3oNIj8d`: shelf number, angle to the next shelf in degrees, and a 22-character code.

## Nodes

| Command | File | Purpose |
|---|---|---|
| `explore` | `b3rb_ros_warehouse.py` | Exploration, shelf detection, navigation and QR reading |
| `detect` | `b3rb_ros_object_recog.py` | Object recognition with a quantized YOLOv5n model |
| `remover` | `b3rb_ros_model_remove.py` | Opens shelf curtains in the simulation (from NXP) |
| `visualize` | `b3rb_ros_draw_map.py` | Shows the SLAM map in a window (optional) |

### Main topics

| Topic | Type | Used for |
|---|---|---|
| `/map`, `/global_costmap/costmap` | `nav_msgs/OccupancyGrid` | Shelf detection and exploration |
| `/camera/image_raw/compressed` | `sensor_msgs/CompressedImage` | Object recognition and QR reading |
| `/shelf_objects` | `synapse_msgs/WarehouseShelf` | Objects seen by `detect` |
| `/shelf_data` | `synapse_msgs/WarehouseShelf` | Final results for each shelf |

See [rosgraph.svg](rosgraph.svg) for the ROS graph.

## Setup

You need Ubuntu 22.04, ROS 2 Humble and the CogniPilot AIRY release.

1. Install CogniPilot by following Part 1 of the [NXP challenge guide](docs/NXP_CHALLENGE_GUIDE.md).
2. Clone this repository into the workspace. Use it instead of the `NXP_AIM_INDIA_2025` template in Part 2 of the guide; the YOLO model is already included.
   ```bash
   cd ~/cognipilot/cranium/src
   git clone https://github.com/Carol-ene/autonomous-warehouse-vehicle.git NXP_AIM_INDIA_2025
   ```
3. Replace the simulator packages with the challenge versions. This deletes any existing copies of these three folders.
   ```bash
   cd ~/cognipilot/cranium/src
   rm -rf dream_world synapse_msgs b3rb_simulator
   git clone -b nxp_aim_india_2025 https://github.com/NXPHoverGames/dream_world.git
   git clone -b nxp_aim_india_2025 https://github.com/NXPHoverGames/synapse_msgs.git
   git clone -b nxp_aim_india_2025 https://github.com/NXPHoverGames/b3rb_simulator.git
   ```
4. Install the Python packages.
   ```bash
   sudo apt install python3-tk
   pip install -r ~/cognipilot/cranium/src/NXP_AIM_INDIA_2025/requirements.txt
   ```

## Run the simulation

```bash
cd ~/cognipilot/cranium
colcon build
source install/setup.bash
ros2 launch b3rb_gz_bringup sil.launch.py world:=nxp_aim_india_2025/warehouse_1 warehouse_id:=1 shelf_count:=2 initial_angle:=135.0 x:=0.0 y:=0.0 yaw:=0.0
```

The [guide](docs/NXP_CHALLENGE_GUIDE.md) has the launch commands for the other three warehouses, Foxglove setup and fixes for common simulator errors.

To view the map, run this in a second terminal:

```bash
source ~/cognipilot/cranium/install/setup.bash
ros2 run b3rb_ros_aim_india visualize
```

To turn off the progress table window, set `PROGRESS_TABLE_GUI = False` in `b3rb_ros_warehouse.py`.

## Contributors

- [Carol-ene](https://github.com/Carol-ene)
- Ishan Singh

## License

Apache 2.0, see [LICENSE](LICENSE). Based on NXP's AIM India 2025 template.
