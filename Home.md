Welcome to the phri_collarobot wiki!

# Create a node in a package

## Add a Node
Create a Python file inside the inner package folder (e.g., my_python_pkg/my_node.py) with this minimal node template:

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.get_logger().info("Node started!")

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()
```
Then register the node as an entry point in setup.py:

```python
entry_points={
    'console_scripts': [
        'my_node = my_python_pkg.my_node:main',
    ],
},
```