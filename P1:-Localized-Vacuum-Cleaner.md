In the [Practice 1 (Localized Vacuum Cleaner)](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/vacuum_cleaner_loc#obstacles-and-color-coding) of the Mobile Robotics course the main goal is to become familiar with map registration, creation of the navigation grid, path planning using the BSA (Backtracking Spiral Algorithm) and reactive piloting to execute the planned route.

<div align="center">
  <img width="791" height="472" alt="Screenshot_2018-06-19-22-38-22" src="https://github.com/user-attachments/assets/52fdb5f1-292c-49d9-a872-2672b2db30f0" />
</div>

This will be done in the plataform [Unibotics](https://unibotics.org/)

<div align="center">
  <img width="970" height="250" alt="logo_unibotics_sinfondo" src="https://github.com/user-attachments/assets/1400f539-08d5-4531-a5de-e9861bd871d8" />
</div>

# Index
1. [Map registration](#map-registration)  
2. [Creation of the navigation grid](#creation-of-the-navigation-grid)  
3. [Path planning using BSA](#path-planning-using-bsa)  
4. [Reactive piloting to execute the planned route](#reactive-piloting-to-execute-the-planned-route)
5. [Program flow](#program-flow)
6. [Final results](#final-results)

# Map registration

The first step of the practice was to register the map, therefore to establish a transformation between the simulation world coordinates (x, y) and the pixel coordinates (i, j) of the occupancy grid map.

### Reference points

To compute this transformation, I collected four reference points at the corners of the map, both in pixel coordinates (i, j) and in world coordinates (Pose3D):

- Upper left corner: (i=49, j=69) → (x=5.133, y=−3.299)  
- Upper right corner: (i=979, j=312) → (x=−3.728, y=−0.893)  
- Lower left corner: (i=50, j=995) → (x=5.140, y=5.557)  
- Lower right corner: (i=852, j=997) → (x=−2.529, y=5.563)  

I got them by using the original image of the map and a small python script to click and read the pixels. With two points per axis it is possible to derive the linear relationships between world and pixel coordinates.

### Transformation equations

By computing the slope and intercept for both axes, I obtained the following linear equations:

- Horizontal axis:  
i ≈ 587.3 − 104.95 · x

- Vertical axis:  
j ≈ 413.8 + 104.6 · y

These allow mapping from world to pixels.

To go in the opposite direction (pixels to world), the equations are inverted:

x = (587.3 − i) / 104.95  
y = (j − 413.8) / 104.6

# Creation of the navigation grid

I convert the map to grayscale using NumPy and build a binary obstacle mask by thresholding (THRESH_OBSTACLE). To get a grid, I divide the image into square blocks whose size corresponds to the chosen cell size in meters (converted to pixels).

A cell is marked as occupied if the fraction of obstacle pixels in its block exceeds CELL_OCCUPANCY_RATIO. I also render a base image where free space is gray, obstacles are black, and grid lines are drawn to visually check the discretization.

To keep the grid consistent even if scales are slightly different, I average the horizontal and vertical pixels-per-meter values when computing the cell size.

For the grid configuration, I looked for a balance between map detail and good cleaning. A smaller cell size gives more precision when planning, but it also could cause an over cleaning:

<img width="287" height="309" alt="Screenshot from 2025-10-02 22-58-43" src="https://github.com/user-attachments/assets/f6fbca2c-2eea-44c4-8a75-f2e5f6086e8f" />

<img width="287" height="309" alt="Screenshot from 2025-10-03 18-59-11" src="https://github.com/user-attachments/assets/e645449c-c964-46e7-a8a0-79f57e87ccb0" />

<img width="285" height="292" alt="Screenshot from 2025-10-04 12-59-36" src="https://github.com/user-attachments/assets/2520bc7a-5ad8-4064-804c-242ddb863183" />

I had trouble tunning the thresholding parameters to correctly separate obstacles from free space on the map like it can be seen in the first images. If the threshold is too low, some walls disappear. If it is too high, large free areas are mistakenly marked as occupied. I adjusted it so that the occupancy mask matched the visible map walls closely, using the visual output as feedback.

This first ones I thought were good with making bigger the obstacles, but soon after testing the navigation I discovered that I needed a little more adjustment. I reached this map as a resault:

<img width="577" height="292" alt="Screenshot from 2025-10-07 14-25-22" src="https://github.com/user-attachments/assets/e9c015e6-2a5f-48c5-a69d-0467c1532603" />

# Path planning using BSA

Once the map and grid were ready, I implemented a full coverage planner following the Backtracking Spiral Algorithm (BSA), as described in the practice instructions. The goal of this algorithm is to visit every reachable cell of the grid, similar to how a real vacuum cleaner would move across a floor.

The algorithm keeps track of the robot’s current heading (north, east, south, west) and maintains a visited mask that records which cells have already been covered. From each cell, it tries to move according to a fixed priority order: first straight ahead, then to the right, then to the left, and finally backwards. This simple local rule generates a spiral-like motion that naturally expands coverage around the robot without unnecessary turns.

When there are no unvisited free cells nearby, the algorithm performs a relocation step. It searches for the nearest "frontier" cell, wich is a visited cell that still has at least one unvisited free neighbor, using a breadth-first search (BFS) like mentioned in class. The BFS returns a sequence of cells leading to that frontier, and the robot follows this path before resuming the normal spiral exploration. By alternating between local movement and relocation, the BSA ensures that the robot eventually visits all free cells of the map without getting stuck.

To make the process easier to follow, each cell is drawn with a color depending on its role: normal forward moves, turns, and relocation steps are all displayed with different tones in the WebGUI visualization. This allows me to clearly see the coverage progress and confirm that the algorithm explores the entire map efficiently and without leaving gaps.

https://github.com/user-attachments/assets/36e697ce-ccc6-4d00-aa2d-4cbe625cf600

# Reactive piloting to execute the planned route

After generating the complete coverage path with the BSA planner, the next step was to execute it smoothly in the simulation. To do this, I implemented a two-phase reactive controller that drives the robot from one cell center to the next while maintaining stability and precision.

The controller works in two main stages:

1. Align phase: the robot rotates in place until its orientation matches the direction of the next target cell. The rotation continues until the angular error is within a small tolerance, ensuring the robot is correctly aligned before moving.  
2. Go phase: once aligned, the robot moves forward with proportional linear and angular velocities. The angular speed continuously corrects the heading while the linear speed increases with distance but is limited by a maximum value to keep motion smooth.

If the angular error becomes too large while moving, the controller automatically reduces the linear velocity to prevent the robot from cutting corners or overshooting the target. The distance tolerance that determines when a cell is considered "reached" scales with the grid resolution, allowing consistent behavior for different cell sizes. In addition, both velocities are clamped to predefined limits, and the angle is wrapped within a range of [-pi, pi) to maintain numerical stability. This reactive control approach provides reliable alignment and smooth transitions without the need for complex path tracking.  

Finally, I combined the control logic with the visualization loop so that the grid updates continuously during execution. As the robot progresses, the map is repainted showing the visited cells in different colors, and the robot’s current poistion is displayed in real time through the WebGUI. This live feedback confirms that the planned route is being followed correctly and that the coverage evolves as expected.

For the controller gains, the goal was to make the robot’s movement smooth and stable. Too much angular gain causes oscillations, while too little makes turns slow and inaccurate. Similarly, the linear gain controls how quickly the robot approaches the target cell. It must be high enough to move efficiently but not so high that it overshoots. After a few trials, I reached a combination that produces steady motion without overshooting or jerky corrections.

[video 1 tuning nav.webm](https://github.com/user-attachments/assets/002bec27-faee-4819-a5d9-7828e79ea25e)

[video 2 tuning nav.webm](https://github.com/user-attachments/assets/58ed3519-6820-4b4b-a7a3-e9da67ae7b9c)

I also defined tolerances for orientation and distance to determine when a cell is considered "reached". These thresholds prevent the robot from endlessly fine-tuning its position and allow the algorithm to progress naturally to the next cell. This also makes the system more robust against small localization errors.

# Program flow

Here is how the system works step by step:

### Map loading and preprocessing
The program starts by loading the map image through WebGUI. Once the image is available, it is converted to grayscale and thresholded to create an obstacle mask, where dark pixels represent walls or obstacles. Using the calibration constants, the code calculates the cell size in pixels according to the chosen cell size in meters. With this, an occupancy grid is generated to represent free and occupied areas, and a base visualization image is prepared to draw on during execution.

### Robot initialization
The robot’s current pose is obtained from HAL and converted from world coordinates to pixel coordinates, and then to grid coordinates. This allows the program to determine in which grid cell the robot starts. If the starting cell happens to be marked as occupied, the algorithm searches for a nearby free neighbor to ensure that the initial position is valid.

### Path planning phase
Before the robot begins to move, the BSA is executed once to compute the full coverage path. The algorithm explores the entire free area of the grid and produces a sequence of cells that ensures complete coverage. Each step of the planned path is stored along with a specific color code used later for visual feedback, such as different colors for forward moves, turns, and relocations.

### Navigation loop
During runtime, the program iterates through the list of planned cells: the next target cell is converted from grid coordinates to world coordinates, the reactive controller is activated to align the robot toward the target and drive it until it reaches the cell center and once reached, the corresponding cell is marked as visited in the runtime state to update progress.

### Visualization and updates
At each iteration, the program updates the visualization by drawing all the cells that have already been covered. The current frame is sent to WebGUI, showing both the robot position and the progress of the coverage in real time. This makes it easy to verify that the algorithm correctly follows the planned path and that no areas are left uncovered.

Finally, the main loop runs at 15 Hz, which provides smooth control and visualization.

# Final result

[![Final result video](https://img.youtube.com/vi/SAFCLz9o-L0/0.jpg)](https://youtu.be/SAFCLz9o-L0)