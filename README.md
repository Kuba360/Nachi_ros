# Nachi MZ04 ROS 2 Integration

This repository documents the packages and configuration for integrating the Nachi MZ04 manipulator with ROS 2, MoveIt 2, and `ros2_control` on Windows 11. `pixi` is used to run ROS 2 packages on Windows because the Nachi OpenNR-IF library requires a Windows environment. This repository is for documentation purposes only; running it requires the Nachi OpenNR library. Trajectory tracking with the real manipulator succeeded for small displacements and accelerations.

The `ros2_control` layout and configuration patterns are based on `ros2_control_demos`.

## Packages and files

- Description / URDF package:
  - `nachi.urdf.xacro`: Robot model, joint definitions, kinematics, and `ros2_control` hardware interface tags.
  - Mesh files: Visual and collision geometry for each link.
- Bringup / launch package:
  - `moveit.launch.py`: Starts `robot_state_publisher`, `ros2_control_node`, controller spawners, MoveIt 2, and RViz.
  - `nachi_controllers.yaml`: Controller manager parameters and joint trajectory / state controller definitions.
- Hardware interface package:
  - Hardware plugin source and headers: Implements a `ros2_control` hardware plugin that calls the Nachi OpenNR-IF library.
  - `CMakeLists.txt` and `package.xml`: Package metadata, dependencies, and plugin export declarations.
- MoveIt 2 configuration package:
  - SRDF, kinematics, joint limits, and RViz config files used for motion planning and visualization.

https://github.com/user-attachments/assets/85a15829-2c99-4fa1-9b21-20fd3d810b9d
