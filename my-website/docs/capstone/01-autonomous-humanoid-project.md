---
id: autonomous-humanoid-project
title: Capstone - Autonomous Humanoid Project
---

The capstone project for this course is to build the software for an autonomous humanoid robot that can perform a complex, real-world task. This project will bring together all the concepts covered in the course, from ROS2 and simulation to perception, planning, and vision-language-action models.

### The Challenge

The goal is to enable a humanoid robot to respond to a natural language command to find, pick up, and deliver an object in a simulated home environment.

**Example Command:** "Hey robot, please find my water bottle and bring it to me."

### Project Phases

1.  **Robot and Environment Setup:**
    - **Robot:** You will be provided with a URDF model of a humanoid robot.
    - **Environment:** You will be provided with a Gazebo world file representing a home or office environment.
    - **Task:** Your first task is to spawn the robot in the Gazebo world and be able to control it manually using ROS2.

2.  **Mapping and Localization (SLAM):**
    - Use a ROS2 SLAM package (like `slam_toolbox`) to create a map of the environment by teleoperating the robot.
    - Once the map is created, use a localization package (like `amcl`) to enable the robot to track its own position on the map.

3.  **Navigation (Nav2):**
    - Configure and launch the Nav2 stack.
    - Test the robot's ability to navigate to different points in the map by sending goals from RViz2.
    - Tune the Nav2 parameters for reliable and efficient navigation.

4.  **Perception and Object Detection:**
    - Implement a perception pipeline to detect and locate objects in the environment.
    - You can use a pre-trained object detection model (like YOLO) or train your own model on synthetic data generated from the simulator.
    - The output of this module should be the 3D position of detected objects.

5.  **Manipulation:**
    - Implement a motion planning solution (e.g., using MoveIt2) to enable the robot to pick up and place objects.
    - This will involve planning a collision-free path for the robot's arm from its current position to the target object.

6.  **VLA Integration (The "Brain"):**
    - Create a VLA bridge node that integrates all the other components.
    - This node will:
        1.  Receive a natural language command.
        2.  Use a cognitive planning model (e.g., an LLM) to break the command down into a sequence of tasks (e.g., `navigate`, `find`, `pick_up`, `deliver`).
        3.  Call the appropriate ROS2 services or actions for each task (e.g., call Nav2 to navigate, call MoveIt2 to pick up).
        4.  Monitor the progress of the task and handle any errors.

### Final Demonstration

The final project will be a video demonstration of your simulated humanoid robot successfully completing the entire task, from receiving the voice command to delivering the object to the target location.
