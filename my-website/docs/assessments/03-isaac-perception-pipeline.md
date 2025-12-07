---
id: isaac-perception-pipeline
title: Assessment - Isaac Perception Pipeline
---

### Objective

The objective of this assessment is to demonstrate your ability to use NVIDIA Isaac Sim to generate synthetic data, train a perception model, and integrate that model into a ROS2 system.

### The Task

You will build a perception pipeline that can detect and locate a specific object (e.g., a "coke can") in a simulated scene.

1.  **Synthetic Data Generation in Isaac Sim:**
    - Create a scene in Isaac Sim with a table and several objects, including the target object (e.g., a coke can).
    - Use the synthetic data generation tools in Isaac Sim to generate a dataset of at least 1,000 images.
    - For each image, you must generate:
        - The RGB image.
        - Bounding box annotations for the target object.
    - You must use domain randomization to vary the lighting, object positions, and background textures.

2.  **Train an Object Detection Model:**
    - Choose an object detection model architecture (e.g., YOLO, SSD, Faster R-CNN).
    - Train your chosen model on the synthetic dataset you generated.
    - You should achieve a reasonable level of performance on a held-out test set of synthetic images.

3.  **Create a ROS2 Perception Node:**
    - Write a ROS2 node that:
        1.  Subscribes to an image topic from Isaac Sim.
        2.  Runs your trained model on the incoming images.
        3.  If the target object is detected, it should publish a message with the 2D bounding box of the object.
        4.  (Optional Bonus) If you also have a depth camera in your simulation, use the depth data and the camera's intrinsic parameters to calculate and publish the 3D position of the detected object.

### Deliverables

1.  **The Isaac Sim script:** The Python script used to generate your dataset.
2.  **The trained model:** The final trained weights of your object detection model.
3.  **The training script:** The script you used to train your model.
4.  **A ROS2 perception package:** Containing your perception node.
5.  **A README file:** Explaining your entire pipeline, from data generation to running the final perception node.
6.  **A short video:** Demonstrating your perception pipeline in action, showing the Isaac Sim view and an RViz window with the detected bounding boxes overlaid on the image.

### Evaluation Criteria

- **Data Generation:** Is the dataset of sufficient size and variety? Is domain randomization used effectively?
- **Model Training:** Is the model trained correctly? Does it achieve a reasonable performance?
- **ROS2 Node:** Does the perception node correctly subscribe to images, run the model, and publish the results?
- **Documentation:** Is the entire process clearly documented?
