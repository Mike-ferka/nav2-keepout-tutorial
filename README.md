# Nav2 Tutorial: Navigating with Keepout Zones (ROS 2 Jazzy, Simulation)

Follows the official Nav2 tutorial "Navigating with Keepout Zones"
(https://docs.nav2.org/tutorials/docs/navigation2_with_keepout_filter.html),
applied to the TurtleBot3 sandbox world (`tb3_simulation_launch.py`).

## Environment
Ubuntu 24.04 (WSL2), ROS 2 Jazzy, Gazebo Harmonic, Nav2 built from source (`jazzy`).

## Repository contents
- `maps/sandbox_keepout.{pgm,yaml}`: keepout mask drawn on the `tb3_sandbox` map (black = keepout)
- `params/nav2_params.yaml`: Nav2 default params with two changes:
  1. `keepout_filter` (`nav2_costmap_2d::KeepoutFilter`) enabled in global and local costmaps
  2. AMCL `set_initial_pose: true` at the robot spawn pose (-2.0, -0.5), so the `map` frame
     exists at startup. Without it the global costmap times out and Nav2 aborts bringup.
- `params/keepout_params.yaml`: filter mask server + costmap filter info server config
- `nav2_keepout.rosinstall`: pinned upstream repos + this repo

## Setup
```bash
mkdir -p ~/nav2_ws/src && cd ~/nav2_ws
vcs import --input nav2_keepout.rosinstall src
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y
MAKEFLAGS="-j2" colcon build --symlink-install --parallel-workers 2 \
  --packages-up-to nav2_bringup nav2_costmap_filters_demo
```

## Run (all commands from the workspace root `~/nav2_ws`)
Terminal 1: simulation + Nav2 with keepout-enabled params:
```bash
source install/setup.bash
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False \
  params_file:=src/nav2_keepout_tutorial/params/nav2_params.yaml
```
Wait for the RViz Nav2 panel to show **Navigation: active**, then Terminal 2 (mask servers):
```bash
source install/setup.bash
ros2 launch nav2_costmap_filters_demo costmap_filter_info.launch.py \
  params_file:=src/nav2_keepout_tutorial/params/keepout_params.yaml \
  mask:=src/nav2_keepout_tutorial/maps/sandbox_keepout.yaml \
  use_sim_time:=True
```
Terminal 2 loads its nodes into Terminal 1's Nav2 container, so it is normal for it to exit.
If Terminal 1 is restarted, run Terminal 2 again.

## Verify
- RViz: Add → Map → topic `/keepout_filter_mask`, Durability **Transient Local**: the zones overlay the map.
- Send a **Nav2 Goal** on the far side of a keepout zone: the planned path goes around it.

![Keepout demo](image.png)
## Screenshots

![The keepout mask over the map; planned paths go around the zones](media/keepout_mask.png)

*The keepout mask over the map; planned paths go around the zones*

![The keepout mask over the map; planned paths go around the zones](media/keepout_mask.png)

*The keepout mask over the map; planned paths go around the zones*
