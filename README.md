# `skl_talker_listener`— ROS 2 Humble

A ROS 2 Humble (`ament_python`) package in workspace `skill_ws` demonstrating a publisher (`talker`), subscriber (`listener`), and a launch file (`talker_listener_launch.py`).

## Nodes & Architecture

- **`talker` (Publisher Node — `skl_talker_listener/talker.py`)**: Creates a publisher on the `/chatter` topic and publishes incrementing string messages once per second using a ROS 2 timer.
- **`listener` (Subscriber Node — `skl_talker_listener/listener.py`)**: Subscribes to the `/chatter` topic and displays every received message in the console.
- **Launch File (`launch/talker_listener_launch.py`)**: Starts both `talker` (as `skl_talker`) and `listener` (as `skl_listener`) together.

## Topic & Message Type

- **Topic Name**: `/chatter`
- **Message Type**: `std_msgs/msg/String`

## Build the Workspace

```bash
cd ~/skill_ws
colcon build --symlink-install
source install/setup.bash
```

## Run Individual Nodes

Run the publisher:

```bash
ros2 run skl_talker_listener talker
```

Run the subscriber in another terminal:

```bash
ros2 run skl_talker_listener listener
```

## Run Both Nodes Using Launch File

```bash
ros2 launch skl_talker_listener talker_listener_launch.py
```

## Requirements

- Ubuntu with ROS 2 Humble installed
- Python 3
- `colcon` build tools
- `ament_python`
