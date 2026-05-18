# Robotiq Hand-E Control

This workspace includes `src/ros2_RobotiqGripper`, a ROS 2 Humble package for commanding a Robotiq Hand-E gripper through the Universal Robots controller box TCP/IP interface.

This is the path to use for the current physical setup: the gripper/camera assembly is cabled back to the UR controller box, and the robot already works from this PC.

## Safety Before Testing

- Keep the robot in a safe pose before testing the gripper.
- Keep fingers, tools, and parts out of the gripper.
- Test `OPEN` first.
- Make sure the Robotiq gripper is activated from the teach pendant/URCap if required.
- Use the UR controller IP address, not the PC IP address.

## Build

From the workspace root:

```bash
cd /home/idir/workspaces/UR3_ros2
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-select ros2_robotiqgripper
source install/setup.bash
```

## Start The Gripper Service

Replace `<ROBOT_IP>` with the IP address of the UR3e controller box:

```bash
ros2 run ros2_robotiqgripper server.py --ros-args -p IPAddress:=<ROBOT_IP>
```

The driver connects to port `63352` on the UR controller box.

## Open And Close

In another terminal:

```bash
cd /home/idir/workspaces/UR3_ros2
source /opt/ros/humble/setup.bash
source install/setup.bash
```

Open:

```bash
ros2 service call /Robotiq_Gripper ros2_robotiqgripper/srv/RobotiqGripper "{action: 'OPEN'}"
```

Close:

```bash
ros2 service call /Robotiq_Gripper ros2_robotiqgripper/srv/RobotiqGripper "{action: 'CLOSE'}"
```

## How It Works

The service sends simple socket commands to the UR controller box:

```text
OPEN  -> SET POS 0
CLOSE -> SET POS 255
```

It then reads the gripper position with:

```text
GET POS
```

The response includes:

- `success`: whether the service command completed
- `value`: raw gripper position from `0` to `255`
- `average`: percentage closed
- `message`: readable result or error

## If Connection Fails

Check these points:

- The PC can ping the robot controller IP.
- The gripper works from the teach pendant first.
- The Robotiq URCap/server is active on the controller.
- Port `63352` is reachable from the PC.
- You passed the robot controller IP to `IPAddress`, not `0.0.0.0`.

Example quick network check:

```bash
ping <ROBOT_IP>
```
