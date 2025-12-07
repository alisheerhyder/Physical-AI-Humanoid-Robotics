---
id: workstation-requirements
title: Workstation Requirements
---

Developing for Physical AI, especially when using high-fidelity simulators like NVIDIA Isaac Sim, requires a powerful workstation. This section outlines the recommended hardware and software for this course.

### Operating System

- **Ubuntu 20.04 or 22.04:** While ROS2 and other tools are becoming more cross-platform, Linux (specifically Ubuntu) is still the industry standard for robotics development.
- **Windows with WSL2:** It is possible to use Windows with the Windows Subsystem for Linux 2 (WSL2) for much of the ROS2 development. However, for tasks that require a GUI or direct GPU access (like running Isaac Sim), a native Linux installation is strongly recommended.

### Hardware

- **CPU:** A modern multi-core processor is recommended.
  - **Minimum:** Intel Core i5 or AMD Ryzen 5 (8th gen or newer).
  - **Recommended:** Intel Core i7/i9 or AMD Ryzen 7/9 (10th gen or newer).

- **RAM:** Simulation and compiling large C++ codebases are memory-intensive.
  - **Minimum:** 16 GB.
  - **Recommended:** 32 GB or more.

- **GPU (Crucial for Isaac Sim):**
  - **Minimum:** NVIDIA GeForce RTX 20-series (e.g., RTX 2070).
  - **Recommended:** NVIDIA GeForce RTX 30-series or 40-series (e.g., RTX 3080, RTX 4090).
  - **Note:** An NVIDIA GPU is a hard requirement for running Isaac Sim. AMD and Intel GPUs are not supported.

- **Storage:**
  - **Minimum:** 256 GB NVMe SSD.
  - **Recommended:** 1 TB or larger NVMe SSD. The operating system, development tools, and simulators can take up a significant amount of space.

### Software

- **ROS2:** The specific version of ROS2 will be specified in the course materials (e.g., Humble Hawksbill).
- **NVIDIA Isaac Sim:** The required version of Isaac Sim will be specified. This will require installing the NVIDIA Omniverse Launcher.
- **NVIDIA Drivers:** The correct NVIDIA drivers for your GPU must be installed.
- **Gazebo:** The version of Gazebo that is compatible with your ROS2 distribution.
- **Development Tools:**
  - C++ compiler (g++)
  - Python (3.8 or newer)
  - Visual Studio Code (recommended code editor)
  - Git
  - Docker (optional, but useful for creating reproducible environments)
