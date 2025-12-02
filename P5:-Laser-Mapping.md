In [this](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping) exercise of the Mobile Robotics course, the main goal is to implement a simple 2D mapping system using a differential-drive robot equipped with a laser scanner.  
The robot moves around an unknown environment and progressively builds an occupancy map by projecting laser beams into a global reference frame.  
The focus of the practice is understanding how to transform raw laser readings into world coordinates, how to maintain and update a global map, and how to visualize the mapping process in real time while the robot explores the environment.

<div align="center">
<img width="612" height="680" alt="image" src="https://github.com/user-attachments/assets/2628a3ba-ec5b-4705-9625-e567cf9fbee9" />
</div>

This project was developed on the [Unibotics](https://unibotics.org/) platform, which provides the simulation environment and the HAL/WebGUI tools for movement control, pose estimation, laser acquisition, and live map visualization.

<div align="center">
<img width="970" height="250" alt="unibotics_logo" src="https://github.com/user-attachments/assets/60aae973-7296-46f0-ae56-cd8e383d4893" />
</div>

## Index
1. [Laser acquisition and preprocessing](#laser-acquisition-and-preprocessing)  
2. [Coordinate transformations](#coordinate-transformations)  
3. [Occupancy grid construction](#occupancy-grid-construction)  
4. [Robot motion and exploration strategy](#robot-motion-and-exploration-strategy)  
5. [Map updating and visualization](#map-updating-and-visualization)  
6. [Difficulties encountered](#difficulties-encountered)  
7. [Final results](#final-results)
