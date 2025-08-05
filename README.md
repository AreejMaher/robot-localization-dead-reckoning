# Dead Reckoning Localization in ROS

This repository contains a simple ROS package demonstrating robot localization using **Dead Reckoning**. The node subscribes to wheel odometry and IMU data and integrates it over time to estimate the robot's position and orientation.

## ✨ Key Concepts

* **Forward Kinematics:** The robot's local linear velocities (`vx`, `vy`) and angular velocity (`omega`) are calculated using a mecanum wheel forward kinematics model.
* **IMU for Heading:** A Bosch BNO055 IMU provides the absolute orientation (yaw) of the robot. This direct heading measurement is crucial for correcting orientation drift.
* **Coordinate Transformation:** The robot's local velocities (`vx`, `vy`), derived from the wheels, are transformed into the global world frame using the absolute yaw angle provided by the IMU.
* **Position Integration:** The core of dead reckoning is integrating the transformed world-frame velocities (`vx_world`, `vy_world`) and the angular velocity (`omega`) over time to calculate the change in position (`dx`, `dy`, `dtheta`).
* **Baseline for Comparison:** This method is prone to accumulating errors over time due to wheel slippage and sensor noise. It serves as an excellent baseline to compare against more advanced sensor fusion filters like EKF or AMCL.

## 🛠️ Tech Stack

* **Framework:** ROS1
* **Subscribed Topics:** `/Espeeds` (std_msgs/Float32MultiArray)
* **Published Topics:** `/odom` (nav_msgs/Odometry)
* **Hardware:** Bosch BNO055 IMU

## 🚀 How to Run

1.  **Prerequisites:**
    * A working ROS1 installation.
    * This package should be cloned into the `src` folder of your Catkin workspace.
    * The Bosch BNO055 IMU must be connected (e.g., via `/dev/ttyUSB1`) and its driver node running.

2.  **Build the Workspace:**
    Navigate to the root of your Catkin workspace and build the package.
    ```bash
    catkin_make
    ```
4.  **Launch the Localization:**
    Use `rosrun` to start the dead reckoning node.
    ```bash
    rosrun dead_reckoning mainOdom.launch
    ```

