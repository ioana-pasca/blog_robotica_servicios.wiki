In [this](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/marker_visual_loc) exercise of the Mobile Robotics course, the main goal is to estimate the robot pose (x, y, yaw) in a known 2D environment using visual landmarks. The world contains several AprilTags placed at known positions and orientations, and the robot has a monocular camera plus odometry and a laser scanner. When a tag is visible, the pose is computed with a Perspective-n-Point (PnP) method; when no tag is visible, the pose is propagated using only odometry increments, as requested in the assignment.

<div align="center">
<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/78ae796a-616e-4e74-85fe-6c36f56ff413" />
</div>

This project was developed on the Unibotics platform, which provides the simulation, the HAL interface to sensors and actuators, and the WebGUI tools to visualize the estimated pose in real time.

<div align="center">
<img width="970" height="250" alt="unibotics_logo" src="https://github.com/user-attachments/assets/60aae973-7296-46f0-ae56-cd8e383d4893" />
</div>

## Index
1. [AprilTag detection pipeline](#apriltag-detection-pipeline)  
2. [Camera model and pose estimation with PnP](#camera-model-and-pose-estimation-with-pnp)  
3. [From tag pose to robot pose in the world](#from-tag-pose-to-robot-pose-in-the-world)  
4. [Visual pose selection and odometry integration](#visual-pose-selection-and-odometry-integration)  
5. [Program flow](#program-flow)  
6. [Navigation strategy for exploration](#navigation-strategy-for-exploration)  
7. [Difficulties encountered](#difficulties-encountered)  
8. [Final results](#final-results)

# AprilTag detection pipeline

The first step is detecting AprilTags in the camera image. I use the pyapriltags detector configured for the tag36h11 family, which is the one used in the exercise. At every iteration, I read the RGB image from the camera, convert it to grayscale, and run the detector.

For each detected tag, the detector returns the id and the 2D pixel coordinates of its four corners. I only keep detections that exist in the provided YAML map file, because every tag I use must have a known pose in the world. Any detection that is not present in the YAML is discarded, so it cannot introduce wrong corrections.

For debugging, I draw a green rectangle around each detected tag by connecting the four corners. This makes it easy to check that the tag is being detected at the right place and that the corner ordering is stable.

# Camera model and pose estimation with PnP

Once I have the tag corners in the image, I estimate the pose of the tag relative to the camera using a simple pinhole camera model and OpenCV’s solvePnP. The camera intrinsics are approximated from the image size: the principal point is assumed to be the center of the image, distortion is ignored, and the focal length is approximated using the image width.

For the 3D model of the tag, I use the real tag size and define the four corners as a square on the plane z = 0. With these 3D corner coordinates and the 2D detected corners, solvePnP returns a rotation vector and a translation vector that describe the transform from the tag frame to the camera frame.

Although this calibration is approximate, it is accurate enough for this exercise as long as the tags are not extremely far or seen at very extreme angles.

# From tag pose to robot pose in the world

solvePnP provides the pose of the tag in the camera frame, but the final goal is the pose of the robot in the world frame. To achieve this, I first convert the rotation vector into a rotation matrix and then invert the camera–tag transform to obtain the tag–camera transform (transpose for the rotation and the corresponding translation).

From the inverted transform I extract the robot position relative to the tag and a relative yaw, taking into account the axis conventions of the simulator. This step is delicate because OpenCV uses a camera-centric coordinate system that does not match directly the 2D robot frame, so it is important to map forward and lateral directions correctly.

Finally, I combine the relative pose (robot with respect to the tag) with the known tag pose from the YAML map. The tag pose is given as [X, Y, Z, Yaw], so composing both transforms yields the absolute robot pose (x, y, yaw) in world coordinates.

# Visual pose selection and odometry integration

At each iteration, the system may see zero, one, or several tags. For every visible tag that is in the map, I compute a candidate robot pose and also the distance from the robot to that tag. Instead of averaging multiple tags or fusing them with weights, I follow the guideline of the assignment: when more than one tag is visible, I **select the closest one** and use only that tag to update the pose.

The selected pose becomes the current visual estimate of (x, y, yaw). When at least one tag is visible, the estimated pose is directly set to this visual pose obtained via PnP. There is no complex filter or gain scheduling; the visual pose is considered the main source of absolute position whenever a tag is in sight, and the odometry does not “drag” the pose when vision is available.

When no tag is visible, the system cannot correct the pose with vision, so it propagates the pose using only odometry **increments**. I never rely on the absolute odometry pose; instead, I store the last odometry reading and integrate the delta (Δx, Δy, Δyaw) from that reading to the current one, adding it to the running estimate. This matches the requirement that odometry should only be used to measure increments, not as an absolute position sensor.

# Program flow

The program runs in a fixed-frequency loop. Each cycle starts by acquiring the camera image and integrating the odometry increment to update the internal pose estimate. This is equivalent to dead-reckoning between visual corrections.

Then, AprilTag detection is executed on the grayscale image, and each valid tag is converted into a candidate robot pose in the world. If there are candidates, the closest tag is selected and its pose is used as the new estimated pose. If there are no tags, the pose remains purely odometry-based until a tag becomes visible again.

In parallel, the robot executes a simple exploration behavior based on the laser scanner. At the end of each cycle, the estimated pose is sent to WebGUI, and the camera image is shown with the green rectangles around detected tags, which makes it easy to see when the system is using visual localization.

# Navigation strategy for exploration

For exploration, I use a simple bump-and-go strategy driven by the laser sensor. The robot moves forward at a constant linear speed, and when the laser detects an obstacle closer than a given threshold in the frontal sector, it stops and rotates in place.

The rotation is not random: the robot follows a small deterministic list of turn angles in degrees, for example [-90, -145], and each time an obstacle is detected it applies the next turn in the sequence. The actual rotation is measured using odometry yaw differences, so the robot rotates the intended amount and then continues moving forward.

This behavior is not meant to be optimal path planning, but rather a reliable way to make the robot roam around the environment and repeatedly visit regions where different tags are visible.

# Difficulties encountered

The most delicate part of the implementation was handling coordinate frames correctly. Combining the camera frame used by OpenCV, the tag frame, the robot frame, and the world frame described in the YAML map can easily lead to sign errors or axis swaps. A small mistake here can produce a pose that looks reasonable at some positions but diverges in the wrong direction as the robot moves.

Another challenge was deciding how to combine vision and odometry in a way that matched the assignment. Using odometry only for increments, and selecting the closest tag when multiple are visible, leads to a simple and robust behavior: the pose snaps to the tag-based estimate when tags are visible and drifts slowly following odometry when they are not.

Finally, tuning the exploration behavior required experimenting with obstacle distance thresholds and turn angles so that the robot does not get stuck and effectively visits different parts of the environment where tags are placed.

# Final results

With the final implementation, the robot localizes itself quickly whenever an AprilTag enters the camera field of view. The estimated pose aligns with the tag-based PnP solution, and the trajectory remains coherent thanks to odometry increments between tag observations.

When the robot does not see any tag, the pose drifts slowly due to odometry, but as soon as a tag becomes visible again, the estimate is corrected back to the right position. The deterministic bump-and-go exploration makes it easy to reproduce runs, debug the localization pipeline, and verify that the system behaves as expected.

[![Final result video](https://img.youtube.com/vi/QrKQ5tudMqY/0.jpg)](https://youtu.be/QrKQ5tudMqY)
