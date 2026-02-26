# CollaboRobot — Wiki

ROS2 Jazzy system for a collaborative ingredient pick-and-place robot.

---

## Pages

| Page | Contents |
|------|----------|
| [CollaboRobot Actions Package](CollaboRobot-Actions-Package) | Full system overview, build, configuration, pick-and-place workflow, gesture system, CLI tools, ROS interfaces |
| [Operator Slot Guide](Operator-Slot-Guide) | Zone/slot layout, recording status, slot filling logic |
| [Kinova Gen3 — ROS2 Quick Reference](Kinova-Gen3-—-ROS2-Quick-Reference) | Low-level arm, gripper, and carriage/lift topic commands |
| [Perception Setup](Perception-Setup) | Camera and ArUco setup |
| [General ROS2 Issues](General-ROS2-‐-issues) | CycloneDDS fix, known issues |

---

## Quick start

```bash
# 1 — Build
cd ~/collarobot_ws && git pull
colcon build --packages-select collarobot_msgs --symlink-install && source install/setup.bash
colcon build --packages-select collarobot_actions collarobot_controller collarobot_perception --symlink-install && source install/setup.bash

# 2 — Launch (4 terminals)
ros2 launch collarobot_actions collarobot_actions.launch.py   # pick_place + gesture
ros2 run collarobot_controller motion_coordinator_node
ros2 run collarobot_perception state_publisher
ros2 run collarobot_controller controller_node

# 3 — Manual test
ros2 action send_goal /collarobot/move_ingredient \
    collarobot_msgs/action/MoveIngredient '{ingredient_id: 6, destination: "proposal"}'
```

> **DDS:** must set `export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` in every terminal (or add to `~/.bashrc`).
