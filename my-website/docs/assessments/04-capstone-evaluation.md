---
id: capstone-evaluation
title: Assessment - Capstone Evaluation
---

### Objective

The final capstone project is the culmination of all the skills you have learned in this course. The objective is to demonstrate your ability to integrate multiple robotics and AI systems to create a single, autonomous application.

### The Task

As outlined in the [Capstone Project Description](./capstone/01-autonomous-humanoid-project.md), you are to create the software for a simulated humanoid robot that can respond to a natural language command to find, pick up, and deliver an object.

### Deliverables

The primary deliverable is a single, comprehensive video demonstration (5-10 minutes). This video should be well-edited and should clearly show all aspects of your project working together.

The video must include:

1.  **Introduction (30 seconds):**
    - A brief overview of the project and the task.

2.  **SLAM and Navigation Demo (1-2 minutes):**
    - Show the robot creating a map of the environment using SLAM.
    - Show the robot navigating to a goal specified in RViz2, demonstrating that your Nav2 stack is working correctly.

3.  **Perception and Manipulation Demo (1-2 minutes):**
    - Show the robot's perception system identifying the target object. This could be a view in RViz showing the camera feed with bounding boxes.
    - Show the robot successfully picking up the object using your motion planning pipeline.

4.  **Full End-to-End Demo (2-4 minutes):**
    - This is the most important part of the video.
    - Show the user giving the natural language command (e.g., as text input to a terminal).
    - Show the robot executing the full sequence of actions:
        - Navigating to the object's likely location.
        - Searching for and finding the object.
        - Picking up the object.
        - Navigating to the delivery location.
        - Placing the object.
    - This part of the video should be a single, unedited take to show the full autonomy of your system.

5.  **Code and Architecture Overview (1 minute):**
    - A brief walkthrough of your ROS2 package structure and the key nodes in your system. You can use a screen recording of your code with a voiceover.

### Submission

- **Video:** Upload your video to YouTube or another video hosting platform and submit the link.
- **Code:** Push your final code to a GitHub repository and submit the link. The repository must have a detailed README file that explains how to set up and run your project.

### Evaluation Criteria

- **Completeness:** Does the project implement all the required components (SLAM, Navigation, Perception, Manipulation, VLA Integration)?
- **Robustness:** How well does the system work? Does it handle minor errors?
- **Integration:** Are the different components well-integrated? Is the software architecture sound?
- **Clarity of Demonstration:** Does the video clearly and effectively demonstrate the project's capabilities?
- **Documentation:** Is the code well-documented? Is the README file comprehensive?
