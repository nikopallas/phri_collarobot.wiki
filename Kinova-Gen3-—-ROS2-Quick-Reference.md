# Kinova Gen3 — ROS2 Quick Reference

> **Robot:** Kinova Gen3 · **ROS2 Distro:** Jazzy · **OS:** Ubuntu Server 24.04

---

## Table of Contents

1. [Get Robot State](#1-get-robot-state)
2. [Move the Robot](#2-move-the-robot)
   - [joint_trajectory_controller](#via-joint_trajectory_controller)
   - [twist_controller](#via-twist_controller)
3. [Move the Gripper](#3-move-the-gripper)
4. [Camera](#4-camera)
5. [Inspect All Topics](#5-inspect-all-topics)
6. [Carriage & Lift](#6-carriage--lift)

---

## 1. Get Robot State

Subscribe to the joint state topic to read current joint positions:

```bash
ros2 topic echo /joint_states
```

---

## 2. Move the Robot

> ⚠️ **Safety:** Always set target positions to `current position ± small delta` to avoid collisions.

### Via `joint_trajectory_controller`

Publish a joint trajectory directly. Adjust the `positions` array to match your current joint state before running.

```bash
ros2 topic pub /joint_trajectory_controller/joint_trajectory \
  trajectory_msgs/JointTrajectory "{
    joint_names: [joint_1, joint_2, joint_3, joint_4, joint_5, joint_6],
    points: [
      {
        positions: [
          -0.24938852448716187,
           0.17688952315853043,
           0.19167497741173006,
          -1.6844435305207206,
           1.6683766796642718,
           2.0643636311312197
        ],
        time_from_start: { sec: 10 }
      }
    ]
  }" -1
```

---

### Via `twist_controller`

#### Step 1 — Switch to `twist_controller`

```bash
ros2 service call /controller_manager/switch_controller \
  controller_manager_msgs/srv/SwitchController "{
    activate_controllers: [twist_controller],
    deactivate_controllers: [joint_trajectory_controller],
    strictness: 1,
    activate_asap: true
  }"
```

#### Step 2 — Send velocity command

```bash
ros2 topic pub --once /twist_controller/commands geometry_msgs/msg/Twist \
  "{linear: {x: 0.02, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

#### Step 3 — Stop the robot ‼️

```bash
ros2 topic pub --once /twist_controller/commands geometry_msgs/msg/Twist "{}"
```

> ⚠️ **Always stop the robot after a twist command — it will keep moving otherwise.**

---

## 3. Move the Gripper

Control via the gripper action topic.

| Value | State  |
|-------|--------|
| `0.0` | Open   |
| `0.8` | Closed |

```bash
ros2 action send_goal /robotiq_gripper_controller/gripper_cmd \
  control_msgs/action/GripperCommand \
  "{command: {position: 0.0, max_effort: 100.0}}"
```

---

## 4. Camera

Read raw color image stream:

```bash
ros2 topic echo /camera/color/image_raw
```

---

## 5. Inspect All Topics

```bash
ros2 topic list
```

---

## 6. Carriage & Lift

### Read State

```bash
ros2 topic echo /elmo/id1/carriage/position/get
ros2 topic echo /elmo/id1/lift/position/get
```

### Set Position

```bash
# Carriage
ros2 topic pub --once /elmo/id1/carriage/position/set std_msgs/msg/Float32 "{data: 2.9}"

# Lift
ros2 topic pub --once /elmo/id1/lift/position/set std_msgs/msg/Float32 "{data: 0.3}"
```

### Stop

```bash
ros2 topic pub --once /elmo/id1/carriage/stop std_msgs/msg/Empty "{}"
ros2 topic pub --once /elmo/id1/lift/stop std_msgs/msg/Empty "{}"
```

---

## Simulation

For local testing without the physical robot, use the official Kinova ROS2 repo:

```
https://github.com/Kinovarobotics/ros2_kortex
```

---

*Part of the CollaboRobot project — HRI Praktikum*