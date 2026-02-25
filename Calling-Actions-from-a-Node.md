# Calling Actions from a Node

Example Python functions for sending goals to the two main action servers from any other ROS2 node.

> **Action servers and namespaces**
> Both servers run under the `collarobot` namespace, so their full paths are:
> - `/collarobot/gesture_node/gesture`
> - `/collarobot/pick_place_node/pick_place`

---

## Gesture

Runs a named gesture (defined in `gestures.toml`) and optionally returns to a named position afterwards.

**Goal fields**

| Field | Type | Description |
|---|---|---|
| `gesture_name` | `string` | Key in `gestures.toml` — e.g. `"wiggle"`, `"present"`, `"invite"` |
| `return_position` | `string` | Position name to move to after the gesture; `""` to skip |

**Feedback** (2 messages total)

| `state` | When |
|---|---|
| `"EXECUTING"` | Immediately before the trajectory is sent |
| `"RETURNING"` | Before moving to `return_position` (only if one was given) |

`waypoint_index` is always `0` — all waypoints are sent as a single trajectory in one shot. `waypoint_count` tells you the total number of waypoints in the gesture.

**Result**

| Field | Value |
|---|---|
| `success` | `true` on completion, `false` on error or cancel |
| `message` | `"Gesture \"<name>\" complete"` or error/cancel text |

> The goal is **rejected before any feedback** if `gesture_name` is not in `gestures.toml` or if the server is already busy.

```python
import rclpy
from rclpy.action import ActionClient
from collarobot_msgs.action import Gesture


def do_gesture(node, gesture_name: str, return_position: str = 'home') -> bool:
    """
    Send a gesture goal and block until complete.
    Returns True on success, False on failure/abort.

    gesture_name:    one of the keys in gestures.toml ('wiggle', 'present', 'invite')
    return_position: position name to move to after the gesture, '' to skip
    """
    client = ActionClient(node, Gesture, '/collarobot/gesture_node/gesture')
    if not client.wait_for_server(timeout_sec=5.0):
        node.get_logger().error('Gesture action server not available')
        return False

    goal = Gesture.Goal()
    goal.gesture_name = gesture_name
    goal.return_position = return_position

    def on_feedback(feedback_msg):
        fb = feedback_msg.feedback
        node.get_logger().info(
            f'Gesture feedback: {fb.state}  '
            f'({fb.waypoint_index}/{fb.waypoint_count} waypoints)'
        )

    future = client.send_goal_async(goal, feedback_callback=on_feedback)
    rclpy.spin_until_future_complete(node, future)

    goal_handle = future.result()
    if not goal_handle.accepted:
        node.get_logger().error(f'Gesture "{gesture_name}" rejected (server busy or unknown name)')
        return False

    result_future = goal_handle.get_result_async()
    rclpy.spin_until_future_complete(node, result_future)

    result = result_future.result().result
    if result.success:
        node.get_logger().info(f'Gesture done: {result.message}')
    else:
        node.get_logger().error(f'Gesture failed: {result.message}')
    return result.success
```

---

## Pick and Place

Runs the full pick-and-place sequence. Position names default to `"pick"` and `"place"` if left empty.

**Goal fields**

| Field | Type | Description |
|---|---|---|
| `pick_position` | `string` | Position name in `positions.toml`; `""` → uses `"pick"` |
| `place_position` | `string` | Position name in `positions.toml`; `""` → uses `"place"` |
| `ignore_carriage` | `bool` | Skip carriage axis in the pre-run position check |

**Feedback** — one message per step, published before the step executes:

```
"pre_pick"  →  "pick"  →  "pre_pick"  →  "home"  →  "pre_place"  →  "place"  →  "pre_place"
```

If a `pre_<name>` position is not found in `positions.toml`, the step falls back to `"home"`.

**Result**

| Field | Value |
|---|---|
| `success` | `true` on completion, `false` on error or cancel |
| `message` | `"Pick-and-place complete"`, error text, or `"Cancelled"` |

> If the carriage/lift are out of tolerance the action aborts before any feedback is sent — the result `message` describes which axis is off.

```python
import rclpy
from rclpy.action import ActionClient
from collarobot_msgs.action import PickPlace


def do_pick_place(
    node,
    pick_position: str = 'pick',
    place_position: str = 'place',
    ignore_carriage: bool = False,
) -> bool:
    """
    Send a pick-and-place goal and block until complete.
    Returns True on success, False on failure/abort.

    pick_position:    position name in positions.toml, '' → uses 'pick'
    place_position:   position name in positions.toml, '' → uses 'place'
    ignore_carriage:  skip the carriage axis in the pre-run position check
    """
    client = ActionClient(node, PickPlace, '/collarobot/pick_place_node/pick_place')
    if not client.wait_for_server(timeout_sec=5.0):
        node.get_logger().error('PickPlace action server not available')
        return False

    goal = PickPlace.Goal()
    goal.pick_position = pick_position
    goal.place_position = place_position
    goal.ignore_carriage = ignore_carriage

    def on_feedback(feedback_msg):
        node.get_logger().info(f'Pick-place step: {feedback_msg.feedback.state}')

    future = client.send_goal_async(goal, feedback_callback=on_feedback)
    rclpy.spin_until_future_complete(node, future)

    goal_handle = future.result()
    if not goal_handle.accepted:
        node.get_logger().error('PickPlace goal rejected (server busy)')
        return False

    result_future = goal_handle.get_result_async()
    rclpy.spin_until_future_complete(node, result_future)

    result = result_future.result().result
    if result.success:
        node.get_logger().info(f'Pick-place done: {result.message}')
    else:
        node.get_logger().error(f'Pick-place failed: {result.message}')
    return result.success
```

---

## Usage

```python
class MyNode(Node):
    def run(self):
        do_gesture(self, 'wiggle', return_position='home')
        do_pick_place(self, pick_position='pick', place_position='place')
```

> **Note:** `rclpy.spin_until_future_complete` only works if the node is **not** already being spun by a `MultiThreadedExecutor`. If your node uses one, use `threading.Event` + `add_done_callback` instead — see `_gripper()` in `pick_place_node.py` for the pattern.
