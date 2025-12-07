---
id: ros2-project
title: Assessment - ROS2 Project
---

### Objective

The objective of this assessment is to demonstrate your understanding of the core concepts of ROS2, including nodes, topics, services, and launch files.

### The Task

You will create a ROS2 package that simulates a simple "turtlesim" race. The package will consist of two nodes:

1.  **`racer` node:**
    - This node will control a single turtlesim turtle.
    - It should subscribe to a "race command" topic. When it receives a "start" command, it should move the turtle forward in a straight line as fast as possible.
    - When the turtle hits the wall, it should stop, report its finishing time, and wait for the next race.

2.  **`race_controller` node:**
    - This node will manage the race.
    - It should provide a service to add new racers to the race.
    - It should have a "start race" service. When this service is called, it should publish the "start" command to all registered racers.
    - It should monitor the progress of the racers and declare a winner when all turtles have finished.

### Deliverables

1.  **A ROS2 package:** This package should contain your two nodes and a launch file.
2.  **The launch file:** The launch file should start the `turtlesim_node` and your `race_controller` node. It should also have arguments to spawn a configurable number of `racer` nodes.
3.  **A README file:** This file should explain how to build and run your package.
4.  **A short video:** A screen recording demonstrating your turtlesim race in action.

### Evaluation Criteria

- **Functionality:** Does the simulation work as described?
- **Code Quality:** Is the code well-structured, commented, and easy to understand?
- **ROS2 Best Practices:** Have you used ROS2 concepts (nodes, topics, services, launch files) correctly?
- **Documentation:** Is the README file clear and complete?
