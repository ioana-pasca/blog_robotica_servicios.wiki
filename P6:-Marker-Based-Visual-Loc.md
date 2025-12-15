In [this](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/marker_visual_loc) exercise of the Mobile Robotics course, the main goal is to estimate the robot pose (x, y, yaw) in a 2D map by detecting AprilTags with the onboard camera.  
The exercise combines computer vision (marker detection in the image) with geometry (recovering the relative pose between the camera and the tag) and then uses the known tag positions in the world to compute an absolute pose estimate.   In the simulator, three poses are visualized: the real pose (ground truth), the noisy odometry pose, and the pose estimated by my algorithm from the detected markers.

<div align="center">
<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/78ae796a-616e-4e74-85fe-6c36f56ff413" />
</div>

This project was developed on the [Unibotics](https://unibotics.org/) platform, which provides the simulation environment and the HAL/WebGUI tools necessary to control the robot, read the camera image and odometry, and visualize the estimated pose in real time on the map.

<div align="center">
<img width="970" height="250" alt="unibotics_logo" src="https://github.com/user-attachments/assets/60aae973-7296-46f0-ae56-cd8e383d4893" />
</div>

## Index
1. [AprilTag detection pipeline](#apriltag-detection-pipeline)  
2. [Camera model and pose estimation](#camera-model-and-pose-estimation)  
3. [From tag pose to robot pose](#from-tag-pose-to-robot-pose)  
4. [Filtering and multi-tag fusion](#filtering-and-multi-tag-fusion)  
5. [Program flow](#program-flow)  
6. [Difficulties encountered](#difficulties-encountered)  
7. [Final results](#final-results)

# AprilTag detection pipeline

# Camera model and pose estimation

# From tag pose to robot pose

# Filtering and multi-tag fusion

# Program flow

# Difficulties encountered

# Final results
