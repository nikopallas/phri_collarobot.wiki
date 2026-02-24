# CollaboRobot — Actions Package

ROS2 Jazzy workspace for a **Kinova Gen3 6-DOF arm** with **Robotiq gripper**
and **Elmo carriage/lift**.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Package Structure](#package-structure)
3. [Build](#build)
4. [Configuration — positions.toml](#configuration--positionstoml)
5. [Workflow — Pick and Place](#workflow--pick-and-place)
   - [Step 1 — Calibrate the Gripper](#step-1--calibrate-the-gripper)
   - [Step 2 — Set Up Carriage and Lift](#step-2--set-up-carriage-and-lift)
   - [Step 3 — Record Positions](#step-3--record-positions)
   - [Step 4 — Test Individual Moves](#step-4--test-individual-moves)
   - [Step 5 — Run Pick-and-Place](#step-5--run-pick-and-place)
6. [Gesture System](#gesture-system)
   - [Configuration — gestures.toml](#configuration--gesturestoml)
   - [Recording a Gesture](#recording-a-gesture)
   - [Playing a Gesture](#playing-a-gesture)
7. [CLI Tools Reference](#cli-tools-reference)
8. [Pick-and-Place Sequence](#pick-and-place-sequence)
9. [ROS Topics and Actions](#ros-topics-and-actions)

---

## System Overview

```
┌─────────────────────────────────────────────────────┐
│                   Operator / Client                  │
└────────┬────────────────────────────────┬────────────┘
         │ PickPlace action               │ Gesture action
         ▼                                ▼
┌─────────────────────┐        ┌─────────────────────┐
│   pick_place_node   │        │    gesture_node      │
│   (action server)   │        │   (action server)    │
│                     │        │                      │
│  pre-flight check   │◄──┐    │  multi-point traj    │
│  dynamic sequence   │   │    │  smooth interpolation│
│  1 s settle delay   │   └────┤  optional return pos │
└──────────┬──────────┘        └──────────┬───────────┘
           │                              │
           ▼                              ▼
  /joint_trajectory_controller/joint_trajectory
  /robotiq_gripper_controller/gripper_cmd
```

The operator **manually positions the carriage and lift** before triggering a
pick-and-place sequence. The node verifies they are in the correct position
before executing any motion. Gestures can be triggered independently at any time.

---

## Package Structure

```
phri_collarobot/
├── collarobot_msgs/                  # Custom ROS2 interfaces
│   └── action/
│       ├── PickPlace.action          # Pick-and-place action
│       └── Gesture.action            # Gesture action
│
└── collarobot_actions/               # All robot behaviour
    └── collarobot_actions/
        ├── positions.toml            # Named arm positions (edit / record here)
        ├── gestures.toml             # Named gesture waypoint sequences
        ├── pick_place_node.py        # Pick-and-place action server
        ├── gesture_node.py           # Gesture action server
        └── utils/
            ├── record_position.py    # CLI: capture current robot state to TOML
            ├── record_gesture.py     # CLI: interactively record gesture waypoints
            ├── goto_position.py      # CLI: move arm to a named position
            ├── goto_carriage_lift.py # CLI: move carriage/lift to recorded values
            └── test_gripper.py       # CLI: test gripper at a specific position value
```

---

## Build

`collarobot_msgs` must be built **before** `collarobot_actions` because it
generates the action types.

```bash
cd ~/collarobot_ws
git pull

colcon build --packages-select collarobot_msgs --symlink-install
source install/setup.bash

colcon build --packages-select collarobot_actions --symlink-install
source install/setup.bash
```

> `--symlink-install` symlinks Python source files so edits to `.py` files take
> effect immediately without rebuilding. TOML and data files are still copied
> on build — always edit the source files at
> `~/collarobot_ws/src/collarobot_actions/collarobot_actions/positions.toml` and
> `~/collarobot_ws/src/collarobot_actions/collarobot_actions/gestures.toml`.

---

## Configuration — positions.toml

All named arm positions are stored in a single TOML file:

```
~/collarobot_ws/src/collarobot_actions/collarobot_actions/positions.toml
```

### Schema

```toml
# Gripper calibration (0.0 = fully open, 1.0 = fully closed)
gripper_open       = 0.0
gripper_close      = 0.65    # set this after calibrating with test_gripper
gripper_speed      = 1.0     # 0.0–1.0; sent via SetParameters to the controller node
gripper_max_effort = 50.0    # max effort in Newtons passed to GripperCommand

[home]
joints          = [0.0, -0.35, 0.0, -1.57, 0.0, 0.0]
time_from_start = 5.0         # seconds the arm gets to reach this position
carriage        = 1.2500      # optional — used for pre-flight check
lift            = 0.3000      # optional — used for pre-flight check

[pre_pick]
joints          = [...]
time_from_start = 4.0

[pick]
joints          = [...]
time_from_start = 2.5

[pre_place]
joints          = [...]
time_from_start = 4.0

[place]
joints          = [...]
time_from_start = 2.5
```

### Positions used in the sequence

| Name | Role | Notes |
|------|------|-------|
| `pre_<pick>` | Approach height above object | Also used as **retreat** after picking. Falls back to `home` if not found. |
| `pick` | At the object, gripper open | Gripper closes here (after 1 s settle delay) |
| `home` | Safe neutral transit pose | Arm passes through here between pick and place zones |
| `pre_<place>` | Approach height above target | Also used as **retreat** after placing. Falls back to `home` if not found. |
| `place` | At the place target | Gripper opens here (after 1 s settle delay) |

> The pre-positions are derived automatically from the pick/place names. For
> `pick_position: "pick"` the node looks for `pre_pick`; for a custom
> `pick_position: "bin_a"` it looks for `pre_bin_a`. If the pre-position is
> not in `positions.toml` the arm goes via `home` instead.

### Carriage and lift in `[home]`

If `carriage` and/or `lift` are recorded in the `[home]` entry, `pick_place_node`
will **verify** the current position of each axis before starting the sequence.
The tolerance is `±0.05` (same units as `/elmo/id1/*/position/get`). If either
axis is out of tolerance the action is aborted with a clear error message telling
the operator what to adjust.

Pass `ignore_carriage: true` in the goal to skip the carriage check (e.g. when
the carriage axis is not connected).

---

## Workflow — Pick and Place

### Step 1 — Calibrate the Gripper

Find the right closing value for your object using `test_gripper`:

```bash
ros2 run collarobot_actions test_gripper 0.50
ros2 run collarobot_actions test_gripper 0.60
```

The result shows `reached_goal`, final `position`, and `effort`. When it grips
firmly without stalling, update `gripper_close` in `positions.toml`:

```toml
gripper_close = 0.62
```

---

### Step 2 — Set Up Carriage and Lift

Move the carriage and lift to the required position manually or using
`goto_carriage_lift`:

```bash
# Command carriage+lift to the values stored for a named position
ros2 run collarobot_actions goto_carriage_lift home
```

The tool publishes the setpoint, then waits until `/elmo/id1/*/position/get`
confirms arrival within tolerance. It exits once both axes are in position
(or after a 30 s timeout).

---

### Step 3 — Record Positions

Move the robot to each position (e.g. by jogging or gravity compensation mode),
then capture the state:

```bash
ros2 run collarobot_actions record_position home      --time 5
ros2 run collarobot_actions record_position pre_pick  --time 4
ros2 run collarobot_actions record_position pick      --time 2.5
ros2 run collarobot_actions record_position pre_place --time 4
ros2 run collarobot_actions record_position place     --time 2.5
```

Each call:

1. Reads the current `/joint_states`
2. Waits 0.5 s for carriage/lift topics to deliver a value (saves them if available)
3. Writes the entry to `positions.toml`, overwriting only that position

The `--time` value is how many seconds the arm controller is allowed to reach
that position during the sequence. Set it generously — it is better to wait a
little longer than to send the next command while the arm is still moving.

---

### Step 4 — Test Individual Moves

Verify each recorded position looks correct before running the full sequence:

```bash
ros2 run collarobot_actions goto_position home
ros2 run collarobot_actions goto_position pre_pick
ros2 run collarobot_actions goto_position pick
# etc.
```

---

### Step 5 — Run Pick-and-Place

**Terminal 1** — start the action server:

```bash
ros2 run collarobot_actions pick_place_node
```

**Terminal 2** — trigger the sequence with live step feedback:

```bash
# Default: uses "pick" and "place" positions, carriage check enabled
ros2 action send_goal --feedback /collarobot/pick_place \
    collarobot_msgs/action/PickPlace \
    '{ignore_carriage: false, pick_position: "", place_position: ""}'

# Custom positions, skip carriage check
ros2 action send_goal --feedback /collarobot/pick_place \
    collarobot_msgs/action/PickPlace \
    '{ignore_carriage: true, pick_position: "bin_a", place_position: "conveyor"}'
```

Feedback prints the current position name as the arm moves through the sequence.
The result reports `success: true` on completion, or `success: false` with a
reason on failure.

To cancel mid-sequence press `Ctrl+C` in the terminal running `send_goal`.

---

## Gesture System

Gestures are expressive arm movements defined as sequences of joint-space
waypoints. All waypoints are sent to the trajectory controller in a **single
`JointTrajectory` message** so the controller interpolates smoothly between
them.

### Configuration — gestures.toml

```
~/collarobot_ws/src/collarobot_actions/collarobot_actions/gestures.toml
```

#### Schema

```toml
[gesture_name]
description = "Human-readable description"
waypoints = [
    [j1, j2, j3, j4, j5, j6],   # waypoint 1 — joint angles in radians
    [j1, j2, j3, j4, j5, j6],   # waypoint 2
]
times = [1.0, 2.0]               # cumulative seconds from start of gesture
```

Three gestures ship out of the box:

| Gesture | Description | Status |
|---------|-------------|--------|
| `wiggle` | Joint-6 oscillates ±0.3 rad around home (dog-wag) | Ready to use |
| `present` | Draw a circle in the air | **Placeholder** — record real waypoints |
| `invite` | Beckoning / reach-and-retract | **Placeholder** — record real waypoints |

---

### Recording a Gesture

`record_gesture` is an interactive CLI that builds a gesture waypoint-by-waypoint:

```bash
ros2 run collarobot_actions record_gesture invite --description "Beckoning gesture"
```

**Session example:**

```
Recording gesture "invite" — 0 waypoints so far.
[Enter]=snapshot  [u]=undo  [d]=done  [q]=quit
> [Enter]
  Joints: [ 0.0022, -1.2161, -1.3855, -0.0657, -1.3837, -1.5518]
  Cumulative time [+1.0 → 1.0 s]: [Enter]
  Waypoint 1 saved at t=1.0s

Recording gesture "invite" — 1 waypoint so far.
  1. [ 0.0022, -1.2161, -1.3855, -0.0657, -1.3837, -1.5518]  t=1.00s
[Enter]=snapshot  [u]=undo  [d]=done  [q]=quit
> [Enter]
  Joints: [-0.4210, -0.8831, -1.5023, -0.2134, -1.1012, -1.3307]
  Cumulative time [+1.0 → 2.0 s]: 1.5
  Waypoint 2 saved at t=1.5s
> d
Saved gesture "invite" (2 waypoints, total 1.5s) to .../gestures.toml
```

**Commands during recording:**

| Key | Action |
|-----|--------|
| `[Enter]` | Snapshot current joint positions as next waypoint; prompts for cumulative time |
| `[Enter]` at time prompt | Accept default (previous time + 1.0 s) |
| `u` / `undo` | Remove the last recorded waypoint |
| `d` / `done` | Save gesture to `gestures.toml` and exit |
| `q` / `quit` | Exit without saving |

> Times are **cumulative** from the start of the gesture, matching the
> convention in `gestures.toml`. The default suggestion for each waypoint
> is the previous time + 1.0 s.
>
> Re-running with the same gesture name overwrites only that gesture;
> all others in `gestures.toml` are preserved.

---

### Playing a Gesture

**Terminal 1** — start the gesture action server:

```bash
ros2 run collarobot_actions gesture_node
```

**Terminal 2** — trigger a gesture:

```bash
# Play "wiggle", return to home afterwards
ros2 action send_goal --feedback /collarobot/gesture \
    collarobot_msgs/action/Gesture \
    '{gesture_name: "wiggle", return_position: "home"}'

# Play "invite" without returning anywhere
ros2 action send_goal --feedback /collarobot/gesture \
    collarobot_msgs/action/Gesture \
    '{gesture_name: "invite", return_position: ""}'
```

Feedback publishes `state` (`EXECUTING` or `RETURNING`), `waypoint_index`, and
`waypoint_count`. The result reports `success: true` on completion.

> After the gesture finishes the arm settles for **1 s** before the return move
> starts. The return move duration is taken from `time_from_start` in
> `positions.toml` for the named position.

---

## CLI Tools Reference

| Command | Description |
|---------|-------------|
| `record_position <name> [--time SECS]` | Capture current joints + carriage/lift to `positions.toml` |
| `record_gesture <name> [--description "..."]` | Interactively record a gesture waypoint sequence to `gestures.toml` |
| `goto_position <name>` | Move arm to a named position (exits when done) |
| `goto_carriage_lift <name>` | Move carriage/lift to a named position's values (waits for arrival) |
| `test_gripper <value> [--effort N]` | Send a single gripper command and report the result |

---

## Pick-and-Place Sequence

The sequence is built dynamically from the goal's `pick_position` and
`place_position` fields (default: `"pick"` and `"place"`). Pre-positions
(`pre_<name>`) are looked up automatically; if absent, `home` is used instead.

```
IDLE
  │
  ▼  [goal received — carriage/lift pre-flight check passes]
pre_<pick>    → arm moves to approach height above pick zone
  │
  ▼
<pick>        → arm moves to pick position  →  1 s settle  →  gripper CLOSES
  │
  ▼
pre_<pick>    → arm retreats to approach height
  │
  ▼
home          → arm moves to safe transit pose
  │
  ▼
pre_<place>   → arm moves to approach height above place zone
  │
  ▼
<place>       → arm moves to place position  →  1 s settle  →  gripper OPENS
  │
  ▼
pre_<place>   → arm retreats to approach height
  │
  ▼
IDLE          [result: success: true]
```

Any exception at any step immediately aborts the action with `success: false`
and a message describing what failed and where.

---

## ROS Topics and Actions

### pick_place_node

| Type | Name | Message | Direction |
|------|------|---------|-----------|
| Action server | `/collarobot/pick_place` | `collarobot_msgs/action/PickPlace` | in |
| Publisher | `/joint_trajectory_controller/joint_trajectory` | `trajectory_msgs/JointTrajectory` | out |
| Action client | `/robotiq_gripper_controller/gripper_cmd` | `control_msgs/action/GripperCommand` | out |
| Service client | `/robotiq_gripper_controller/set_parameters` | `rcl_interfaces/srv/SetParameters` | out |
| Subscriber | `/joint_states` | `sensor_msgs/JointState` | in |
| Subscriber | `/elmo/id1/carriage/position/get` | `std_msgs/Float32` | in |
| Subscriber | `/elmo/id1/lift/position/get` | `std_msgs/Float32` | in |

### gesture_node

| Type | Name | Message | Direction |
|------|------|---------|-----------|
| Action server | `/collarobot/gesture` | `collarobot_msgs/action/Gesture` | in |
| Publisher | `/joint_trajectory_controller/joint_trajectory` | `trajectory_msgs/JointTrajectory` | out |

### goto_carriage_lift (CLI only)

| Type | Name | Message | Direction |
|------|------|---------|-----------|
| Publisher | `/elmo/id1/carriage/position/set` | `std_msgs/Float32` | out |
| Publisher | `/elmo/id1/lift/position/set` | `std_msgs/Float32` | out |
| Subscriber | `/elmo/id1/carriage/position/get` | `std_msgs/Float32` | in |
| Subscriber | `/elmo/id1/lift/position/get` | `std_msgs/Float32` | in |
