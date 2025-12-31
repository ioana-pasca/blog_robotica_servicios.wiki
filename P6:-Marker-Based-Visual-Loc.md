In [this](https://jderobot.github.io/RoboticsAcademy/exercises/ComputerVision/marker_visual_loc) exercise of the Mobile Robotics course, the main goal is to estimate the robot pose (x, y, yaw) in a known 2D environment using visual landmarks. The world contains several AprilTags placed at known positions and orientations, and the robot has a monocular camera plus odometry and a laser scanner.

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
4. [Filtering and multi-tag fusion](#filtering-and-multi-tag-fusion)  
5. [Program flow](#program-flow)  
6. [Navigation strategy for exploration](#navigation-strategy-for-exploration)  
7. [Difficulties encountered](#difficulties-encountered)  
8. [Final results](#final-results)

# AprilTag detection pipeline

The first step is detecting AprilTags in the camera image. I use the pyapriltags detector configured for the tag36h11 family, which is the one used in the exercise. At every iteration, I read the RGB image from the camera, convert it to grayscale, and run the detector.

For each detected tag, the detector returns the id and the 2D pixel coordinates of its four corners. I only keep detections that exist in the provided YAML map file, because every tag I use must have a known pose in the world. Anything that is detected but not present in the YAML is ignored, so it cannot introduce wrong corrections.

For debugging (and because it helps a lot when tuning), I draw a green rectangle around each detection by connecting the corners. This saved me time because I could quickly see if it was detecting tags too far away or if the corners were unstable.

# Camera model and pose estimation with PnP

Once I have the tag corners in the image, I estimate the pose of the tag relative to the camera. I do this using a simple pinhole camera model and OpenCV solvePnP.

The camera intrinsics are approximated from the image size. The principal point is assumed to be the center of the image, distortion is ignored, and the focal length is approximated using the image width. It is not a perfect calibration, but in this exercise it works well enough as long as the tag is not extremely far away or seen at a very sharp angle.

For the 3D model of the tag, I use the real tag size and define the four corners as a square on the plane z = 0. With the 3D corners and the detected 2D corners, solvePnP returns a rotation vector and a translation vector, which represent the pose of the tag with respect to the camera.

# From tag pose to robot pose in the world

solvePnP gives the tag pose in the camera frame, but the final goal is the robot pose in the world. So the next step is applying the transformations in the right order.

First, I convert the rotation vector into a rotation matrix. Then I invert the camera-to-tag transform to get tag-to-camera (transpose for rotation and the translated vector accordingly). From that, I extract the robot position relative to the tag from the translation components and also compute a relative yaw from the rotation matrix.

This part was the easiest place to make mistakes, because OpenCV uses camera axes that do not match the typical 2D robot axes directly, and the simulator also has its own conventions. After checking the signs and axes, I map the translation so forward and lateral directions match the robot frame in the simulator. Finally, I combine the relative pose with the known tag pose from the YAML file to obtain the absolute robot pose in world coordinates.

# Filtering and multi-tag fusion

In many situations, more than one tag is visible at the same time. Instead of using only one, I compute one pose estimate per tag and then fuse them into a single visual estimate.

Each estimate gets a weight. In my case the weight depends mainly on distance (closer is better) and on how well the tag is facing the camera (a tag seen too sideways usually gives a noisier pose). With those weights, I compute a weighted average for x and y.

For yaw, I do not average angles directly because that can jump near -pi/pi. Instead, I average the sine and cosine of yaw and then rebuild the angle with atan2. This avoids yaw jumps and keeps orientation smooth.

After fusing multiple tags, I apply a low-pass filter to reduce small frame-to-frame noise. Then I merge the filtered visual estimate with the running odometry estimate. If the confidence is high, vision corrects strongly. If it is medium, vision corrects gently. If it is low, I mostly keep odometry until a better detection appears. This way the robot quickly snaps back to a correct pose when a good tag is visible, but it does not jitter when detections are weak.

# Program flow

The program runs in a fixed-frequency loop. Each cycle starts by reading the camera image and updating the internal pose estimate using only odometry increments. I do not trust the absolute odometry pose directly, I only integrate the change from the previous step, so it behaves like dead-reckoning that can be corrected by vision.

After that, I run AprilTag detection and pose estimation. If there are valid detections, I compute one pose per tag, fuse them, filter them, and then correct the running pose depending on the confidence.

At the same time, the robot moves using a simple exploration behavior so it keeps seeing different tags. Finally, the estimated pose is sent to WebGUI and the camera image is displayed with the green rectangles around tags, so it is easy to see when the system is using vision and when it is relying mostly on odometry.

# Navigation strategy for exploration

For navigation I used a simple bump and go behavior. The robot moves forward until the laser detects a wall close in front, then it rotates in place and continues forward again. The goal here is not planning, it is making the robot move around and see tags often.

To keep it easy to debug, the turns are not random. The robot uses a fixed list of turn angles, and each time it detects a wall it applies the next angle in the list. The rotation is measured using odometry yaw integration, so the robot turns the intended amount and then goes forward again. This makes the behavior repeatable, which helped a lot when I was fixing frame issues and tuning the fusion.

# Difficulties encountered

The biggest difficulty was getting the coordinate frames right. Small sign mistakes or swapping axes in the transformation chain can produce an estimate that looks correct for a moment but then moves in the wrong direction or rotates with the wrong sign. I had to check carefully the relation between the OpenCV camera frame, the robot frame, and the world frame from the YAML tags.

Yaw handling was also tricky. When I first tried to average yaw directly, I got jumps near the wrap-around boundary. Using sine and cosine averaging fixed that and made the fused yaw stable.

Another thing that took time was choosing how much to trust vision versus odometry. If I correct too hard with low confidence, the pose jitters. If I correct too softly, odometry drift stays for too long. Using confidence thresholds and different fusion weights made the behavior much more stable.

Finally, the camera intrinsics are approximate. The method still works, but the pose gets worse when the tag is far away or seen at a strong angle, which is why weighting by distance and viewing direction helps.

# Final results

With the final implementation, the robot localizes itself almost instantly whenever it sees an AprilTag, and the estimate stays stable and smooth thanks to filtering and confidence-based fusion. When the robot does not see tags, the estimate continues using odometry increments and drifts slowly, but once a tag appears again the pose is corrected back to the right place. Using repeatable exploration made it much easier to debug and tune everything.

[![Final result video](https://img.youtube.com/vi/QrKQ5tudMqY/0.jpg)](https://youtu.be/QrKQ5tudMqY)
