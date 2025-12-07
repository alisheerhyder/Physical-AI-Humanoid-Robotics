---
id: gazebo-simulation
title: Assessment - Gazebo Simulation
---

### Objective

The objective of this assessment is to demonstrate your ability to create a custom Gazebo world and to build a ROS2 interface to control a robot within it.

### The Task

You will create a simulation of a warehouse environment.

1.  **Create a Gazebo World:**
    - Design a `.world` file that represents a simple warehouse.
    - The world should include:
        - Walls to define the space.
        - Shelving units.
        - Boxes or other objects on the shelves.
        - A "loading zone" and a "storage zone."

2.  **Use a Robot Model:**
    - You will use a pre-existing robot model, such as the TurtleBot3 or a simple differential drive robot of your own design (URDF).

3.  **Create a ROS2 Control Node:**
    - Write a ROS2 node that provides a service to move the robot between the loading zone and a specified storage location.
    - The node should subscribe to the robot's odometry and use a simple PID controller to navigate to the goal. (You are not allowed to use Nav2 for this assessment).
    - The service request will specify the target storage location, and the service response will indicate whether the robot reached the goal successfully.

4.  **Launch File:**
    - Create a launch file that starts Gazebo with your custom world, spawns the robot, and starts your control node.

### Deliverables

1.  **A ROS2 package:** This package should contain your world file, your robot's URDF (if custom), and your control node.
2.  **A launch file:** The launch file to run the entire simulation.
3.  **A README file:** Explaining how to build and run your simulation and how to call the navigation service.
4.  **A short video:** A screen recording of the robot navigating the warehouse.

### Evaluation Criteria

- **Gazebo World:** Is the world file well-formed and does it meet the requirements?
- **Robot Control:** Does the robot navigate successfully to the goal? Is the control logic sound?
- **ROS2 Integration:** Is the ROS2 node and service implemented correctly?
- **Documentation:** Is the README clear and comprehensive?
