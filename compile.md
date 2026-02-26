# Build Instructions

## Prerequisites

**CycloneDDS** (required — FastDDS drops large messages):
```bash
sudo apt install ros-jazzy-rmw-cyclonedds-cpp
echo 'export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> ~/.bashrc
source ~/.bashrc
```

---

## Build order

`collarobot_msgs` must be built first — it generates the action types used by the other packages.

```bash
cd ~/collarobot_ws
git pull

# Step 1 — interfaces
colcon build --packages-select collarobot_msgs --symlink-install
source install/setup.bash

# Step 2 — all other packages (parallel)
colcon build --packages-select collarobot_actions collarobot_controller collarobot_perception --symlink-install
source install/setup.bash
```

> `--symlink-install` symlinks `.py` files so code edits take effect without rebuilding.
> TOML and JSON data files are **copied** on build — always edit the source files in `~/collarobot_ws/src/`.

---

## After changing action definitions

If you modify any `.action` file in `collarobot_msgs/action/`, rebuild msgs and then all dependent packages:

```bash
colcon build --packages-select collarobot_msgs --symlink-install && source install/setup.bash
colcon build --packages-select collarobot_actions collarobot_controller --symlink-install && source install/setup.bash
```

---

## Run the full system

```bash
# Terminal 1 — robot motion nodes
ros2 launch collarobot_actions collarobot_actions.launch.py

# Terminal 2 — motion coordinator
ros2 run collarobot_controller motion_coordinator_node

# Terminal 3 — perception
ros2 run collarobot_perception state_publisher

# Terminal 4 — main controller
ros2 run collarobot_controller controller_node
```
