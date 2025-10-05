In the [Practice 1 (Localized Vacuum Cleaner)](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/vacuum_cleaner_loc#obstacles-and-color-coding) of the Mobile Robotics course the main goal is to become familiar with map registration, creation of the navigation grid, path planning using the BSA (Backtracking Spiral Algorithm) and reactive piloting to execute the planned route.

This will be done in the plataform [Unibotics](https://unibotics.org/)

<div align="center">
  <img width="970" height="250" alt="logo_unibotics_sinfondo" src="https://github.com/user-attachments/assets/1400f539-08d5-4531-a5de-e9861bd871d8" />
</div>

# Index
1. [Map registration](#map-registration)  
2. [Creation of the navigation grid](#creation-of-the-navigation-grid)  
3. [Path planning using BSA](#path-planning-using-bsa)  
4. [Reactive piloting to execute the planned route](#reactive-piloting-to-execute-the-planned-route)  

# Map registration

The first step of the practice was to register the map, therefore to establish a transformation between the simulation world coordinates (x, y) and the pixel coordinates (i, j) of the occupancy grid map.

## Reference points

To compute this transformation, I collected four reference points at the corners of the map, both in pixel coordinates (i, j) and in world coordinates (Pose3D):

- Upper left corner: (i=49, j=69) → (x=5.133, y=−3.299)  
- Upper right corner: (i=979, j=312) → (x=−3.728, y=−0.893)  
- Lower left corner: (i=50, j=995) → (x=5.140, y=5.557)  
- Lower right corner: (i=852, j=997) → (x=−2.529, y=5.563)  

I got them by using the original image of the map an a python script. With two points per axis it is possible to derive the linear relationships between world and pixel coordinates.

## Transformation equations

By computing the slope and intercept for both axes, I obtained the following linear equations:

- Horizontal axis (i ↔ x):
i ≈ 587.3 − 104.95 · x

- Vertical axis (j ↔ y): 
j ≈ 413.8 + 104.6 · y

These allow mapping from world to pixels.

To go in the opposite direction (pixels to world), the equations are inverted:

x = (587.3 − i) / 104.95

y = (j − 413.8) / 104.6

# Creation of the navigation grid

I tried various configurations until y reached one which I am happy about:
 
<img width="287" height="309" alt="Screenshot from 2025-10-02 22-58-43" src="https://github.com/user-attachments/assets/f6fbca2c-2eea-44c4-8a75-f2e5f6086e8f" />

<img width="287" height="309" alt="Screenshot from 2025-10-03 18-59-11" src="https://github.com/user-attachments/assets/e645449c-c964-46e7-a8a0-79f57e87ccb0" />

<img width="285" height="292" alt="Screenshot from 2025-10-04 12-59-36" src="https://github.com/user-attachments/assets/2520bc7a-5ad8-4064-804c-242ddb863183" />


# Path planning using the BSA (Backtracking Spiral Algorithm) coverage method

# Reactive piloting to execute the planned route