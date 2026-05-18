# Workspace Structure

The active project path is:

```text
/home/idir/workspaces/UR3_ros2
```

The workspace was moved out of `Desktop/TER` so project code lives in a stable development directory instead of a desktop folder.

## Source Repositories

The `src/` directory contains upstream repositories checked out at known commits:

| Path | Branch | Purpose |
| --- | --- | --- |
| `src/Universal_Robots_Client_Library` | `master` | Universal Robots client library |
| `src/Universal_Robots_ROS2_Description` | `humble` | UR robot description, meshes, xacro, configuration |
| `src/Universal_Robots_ROS2_Driver` | `humble` | Real robot driver, bringup, calibration, controllers, MoveIt config |
| `src/Universal_Robots_ROS2_Gazebo_Simulation` | `humble` | Gazebo simulation launch/configuration |
| `src/control_msgs` | `humble` | Control-related ROS messages/actions |
| `src/control_toolbox` | `humble` | Control utilities and filters |
| `src/kinematics_interface` | `humble` | Kinematics plugin interfaces |
| `src/realtime_tools` | `humble` | Realtime-safe ROS helper tools |
| `src/ros2_control` | `humble` | ROS 2 control framework |
| `src/ros2_controllers` | `humble` | Standard controller implementations |
| `src/ros2_RobotiqGripper` | `humble` | ROS 2 service driver for Robotiq Hand-E open/close commands through the UR controller box |
| `src/ur_msgs` | `humble-devel` | Universal Robots message definitions |

## Generated Directories

The following directories are generated locally and should not be committed:

```text
build/
install/
log/
```

They can be removed and recreated with `colcon build`.

## Dependency Metadata

This workspace includes two dependency descriptions:

- `.gitmodules` preserves the existing Git submodule-style layout.
- `UR3_ros2.repos` pins each source repository to the current commit for reproducible `vcs import`.

Prefer `UR3_ros2.repos` for ROS workspace recreation and `.gitmodules` for normal Git submodule operations.
