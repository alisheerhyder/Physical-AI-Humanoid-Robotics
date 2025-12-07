---
id: edge-ai-kits
title: Edge AI Kits
---

While a powerful workstation is essential for development and simulation, the ultimate goal is to deploy our AI models on a physical robot. These robots are often resource-constrained and cannot run a powerful GPU like the one in a workstation. This is where Edge AI kits come in.

An Edge AI kit is a small, power-efficient computer designed to run AI inference at the "edge" (i.e., on the device itself, without needing to send data to the cloud).

### NVIDIA Jetson Series

The NVIDIA Jetson series is the most popular platform for Edge AI in robotics. These are small, single-board computers that include a CPU, GPU, and memory, all on a single module.

- **Jetson Nano:**
  - An entry-level kit, great for learning and for simple AI tasks.
  - Not powerful enough for most complex robotics applications.

- **Jetson Orin Nano:**
  - A significant step up from the original Nano.
  - A good choice for robots that need to run modern perception models but have tight power and size constraints.

- **Jetson AGX Orin:**
  - The flagship of the Jetson line.
  - A powerhouse for Edge AI, capable of running multiple complex AI models in parallel.
  - It is often used as the main "brain" for autonomous mobile robots, drones, and humanoid robots.

### Why Use a Jetson?

- **Power Efficiency:** Jetsons are designed to provide the maximum AI performance for a given power budget, which is critical for battery-powered robots.
- **CUDA and TensorRT:** The Jetson platform runs the same CUDA and TensorRT software as NVIDIA's workstation GPUs. This means you can train a model on a workstation and then optimize and deploy it on a Jetson with a relatively smooth workflow.
- **Ecosystem:** There is a large ecosystem of carriers boards, cameras, and other peripherals designed specifically for the Jetson platform.

### Other Edge AI Platforms

- **Raspberry Pi 5:** While the Raspberry Pi is a fantastic single-board computer, its AI performance is significantly lower than the Jetson series. It can be used for very simple AI tasks, often with the help of a neural network accelerator (like a Google Coral USB stick).
- **Google Coral Dev Board:** This board features Google's Edge TPU, which is a highly efficient accelerator for TensorFlow Lite models. It's a good choice for applications that are heavily based on the TensorFlow ecosystem.

For this course, while we will be working in simulation, the software we develop could be deployed on a platform like the Jetson AGX Orin to control a physical humanoid robot.
