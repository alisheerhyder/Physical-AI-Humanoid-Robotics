---
id: robot-lab-options
title: Robot Lab Options
---

While this course is focused on simulation, it's helpful to understand the hardware that would be used in a real-world Physical AI lab. Building a humanoid robot from scratch is a massive undertaking, so most researchers and developers start with a pre-built platform.

### Humanoid Robot Platforms

- **Unitree H1:**
  - One of the most advanced and dynamic humanoid robots available today.
  - Known for its impressive agility and athletic capabilities.
  - A high-end research platform.

- **Agility Robotics Digit:**
  - A bipedal robot designed for logistics and package handling tasks.
  - It has a unique design that is optimized for walking and carrying objects.
  - Used by companies like Amazon in their warehouses.

- **Sanctuary AI Phoenix:**
  - A humanoid robot focused on general-purpose tasks and human-robot interaction.
  - It has highly dexterous hands and is designed to work in human environments.

- **Apptronik Apollo:**
    - A new humanoid robot designed for a wide range of tasks, from logistics to manufacturing.

### Components of a Robot Lab

- **The Robot:** The centerpiece of the lab.
- **Motion Capture System:**
  - A system of cameras (like Vicon or OptiTrack) that can track the precise position and orientation of the robot and other objects in the lab.
  - This is crucial for "ground truth" data when evaluating SLAM and navigation algorithms.
- **Safety Equipment:**
  - E-stops (emergency stop buttons).
  - A safety harness or gantry to prevent the robot from falling, especially in the early stages of development.
- **Development Workstations:** The powerful workstations required to run the simulation and development tools.
- **Networking:** A dedicated, high-speed network to ensure reliable communication between the workstations and the robot.

### Starting with a Smaller Robot

Before moving to a full-sized humanoid, it's common to start with a smaller, less expensive robot to learn the fundamentals.

- **TurtleBot 4:**
  - The standard reference platform for learning ROS2.
  - It's a wheeled robot with a LiDAR and a camera, making it a great platform for learning SLAM and navigation.
- **Robot Arm:**
  - A stationary robot arm (like a Universal Robots UR5 or a Franka Emika Panda) is a great way to learn about manipulation and motion planning with MoveIt2.

The skills you learn in this course on a simulated humanoid are directly transferable to controlling any of these real-world robots, as they all typically use ROS2 as their primary software interface.
