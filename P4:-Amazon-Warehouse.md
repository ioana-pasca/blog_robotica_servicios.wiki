In [this](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/amazon_warehouse/) exercise of the Mobile Robotics course, the main goal is to implement a warehouse robot capable of navigating autonomously inside a dense environment full of shelves and narrow corridors. The robot must start at a shelf, compute a path to a drop zone, and then execute that path robustly while visualizing its progress on the warehouse map.

<div align="center">
<img width="800" height="600" alt="amazon_warehouse_image" src="https://github.com/user-attachments/assets/1abffe0d-f2f8-4bf7-bec8-f7082c809e23" />
</div>

This project was developed on the [Unibotics](https://unibotics.org/) platform, which provides both the warehouse simulator and the HAL/WebGUI tools necessary to control the robot, read its sensors, convert poses, and visualize the map in real time.

<div align="center">
<img width="970" height="250" alt="unibotics_logo" src="https://github.com/user-attachments/assets/60aae973-7296-46f0-ae56-cd8e383d4893" />
</div>

---

## Index
1. [Map registration](#map-registration)  
2. [Path planning with OMPL](#path-planning-with-ompl)  
3. [Reactive control and navigation](#reactive-control-and-navigation)  
4. [Program flow](#program-flow)  
5. [Difficulties encountered](#difficulties-encountered)  
6. [Final results](#final-results)

---

# Map registration

The first and most important step of the practice is getting the map calibration right. Without a correct transformation between world coordinates and image pixels, nothing else works — paths are shifted, obstacles are checked in the wrong place, and the robot ends up “planning through walls”.

Because of this, I spent a lot of time trying different approaches to compute the transformation. I actually attempted a more sophisticated method at first (using two-point scaling per axis and trying to infer rotation), but after several failures and inconsistent mappings I decided to fall back to the method used in Practice 1. That method is simple but extremely reliable: measure four reference points (one per corner), fit two linear equations, and use them consistently for all conversions.

In this practice, this calibration is used constantly: to draw the robot on the map, to translate OMPL states into pixels for collision checking, and to paint the planned path in the WebGUI. One detail that mattered here is that the warehouse map axes are not aligned in the “intuitive” way, so the horizontal pixel coordinate depends on one world axis and the vertical pixel coordinate depends on the other. Once I accepted that and stopped trying to force a symmetric mapping, the robot localization finally matched the map perfectly.

To ensure correctness, I repeated the calibration several times, manually comparing pairs of reference points and adjusting the constants until the robot’s position matched perfectly with its expected pixel location on the map. When the calibration was right, the robot footprint stayed inside the free corridors on the map even while turning near shelves, which was the best sanity check.

---

# Path planning with OMPL

Once the coordinate transformation works, the next step is path planning. For this practice I used the OMPL library, which is already integrated in Unibotics. The planner runs on a 2D state space (x, y). Even if the robot has orientation, I found it cleaner to let OMPL generate a geometric path and handle heading in the controller.

The map is loaded as an image and converted to a grayscale occupancy representation. With a simple threshold, darker pixels become obstacles (shelves) while lighter pixels are free space. That binary obstacle mask is then expanded with a dilation step. I did this because the raw map is a bit optimistic: if you plan right on the obstacle boundary, the real robot width makes you collide in narrow aisles. Inflating the shelves gives a safety margin so OMPL naturally plans through the middle of corridors.

A nice detail of the final solution is that I use two different inflation maps: one normal inflation for the trip toward the shelf, and a bigger inflation for the return. This is because once the robot lifts the shelf, its effective size increases and it needs more clearance to avoid clipping corners. With that change, the return path stopped grazing shelves and became much more realistic.

After OMPL finds a solution, I simplify and smooth the path to remove jagged zig-zags, then interpolate it into a dense list of waypoints. The interpolation is important because the controller follows the path with a lookahead strategy, so having enough intermediate points avoids sharp heading jumps.

Every time a new path is generated (to the shelf or back to the drop zone) it is sent to WebGUI for visualization. When everything is set correctly, the path clearly follows aisles and never enters shelf areas, and the difference between normal and carrying inflation is visible because the return path tends to be slightly more centered in wide corridors.

---

# Reactive control and navigation

Once a path has been computed, the robot must follow it precisely. The aisles are narrow, so even small heading errors can make the robot scrape against a shelf. The controller I ended up with is based on a pure pursuit style idea: at each step, instead of aiming for the closest waypoint, I aim for a point several waypoints ahead. That makes turning smoother, avoids oscillations, and gives the robot time to align naturally before corners.

To keep the waypoint tracking stable, I first search in a small window around the current waypoint index to find the closest waypoint to the robot. This prevents the robot from jumping backward in the path if it overshoots slightly. Once I have the closest index, I choose a lookahead index ahead of it and compute the desired heading to that target point.

Angular velocity is controlled with a proportional + derivative term on the heading error. The proportional part is what makes the robot steer toward the target, and the derivative term dampens sudden changes so the robot doesn’t over-correct after tight turns. Linear speed is proportional to distance to the lookahead point, but also scaled down by the cosine of the heading error. That trick helped a lot: if the robot isn’t facing the target yet, it slows down automatically instead of charging forward while turning.

When the robot is carrying the shelf, I reduce maximum linear velocity but keep the same steering logic. The return feels calmer and safer, and with the inflated map it avoids any close passes.

Between the two trips there is also a small alignment phase: once the robot reaches the shelf, it turns to face the drop zone direction before lifting. This makes the return start cleaner and avoids the robot needing a harsh turn immediately after picking up the shelf.

---

# Program flow

The structure of the full program follows a clear sequence, almost like a small state machine:

### 1. Map loading and preprocessing  
The warehouse image is loaded through WebGUI, converted to grayscale, and thresholded into a binary obstacle mask. Two inflated versions of this mask are created: one for normal navigation and one for the robot while carrying. This preprocessing is what OMPL uses later for collision checking.

### 2. Plan path to the shelf  
Using the robot’s current pose as the start state, OMPL computes a path to the shelf. If a solution is found, it is smoothed and interpolated and then stored as the active path.

### 3. Follow the shelf path  
The controller starts tracking waypoints using a lookahead target. The robot progresses along the path until it is within a small distance of the final OMPL goal.

### 4. Align and lift  
Once at the shelf, the robot rotates to face the drop zone and then lifts the shelf. This is also the moment where the inflated obstacle map is switched to the “carrying” version.

### 5. Plan return path  
OMPL is executed again, now with the carrying inflation enabled, producing a safer path back to the drop zone.

### 6. Follow the return path and drop  
The robot follows the return path with the same controller but reduced max speed. When it reaches the goal tolerance, it puts the shelf down and stops.

Throughout the full loop, the map is repainted every iteration, showing inflated obstacles when relevant and drawing the active path in pixels. This continuous visualization helped a lot to debug both calibration and controller behavior.

---

# Difficulties encountered

This practice was not as straightforward as it looked, and several issues slowed down the development:

### Localization attempts that failed  
At first, I tried new methods to compute the world–pixel mapping automatically using image scaling and bounding-box heuristics. None of them produced consistent mappings, and some generated mappings that worked for one area of the warehouse but drifted badly in others. After wasting time trying to be “fancy”, I went back to the reliable method from Practice 1: explicit reference points and linear equations. Once I did that, everything immediately lined up.

### Planner paths cutting too close to shelves  
Early versions of the obstacle mask were too thin, so OMPL believed some shelf borders were free. This produced paths that technically looked valid but made the robot clip corners in the real run. Adding obstacle inflation fixed this, and using a larger inflation while carrying made the return much safer.

### Controller oscillations in aisles  
With an early version of the controller, the robot tended to zig-zag slightly in long corridors and over-steer after crossing an intersection. Using a lookahead target plus a derivative term on heading error reduced that a lot and made the trajectory smooth.

### Goal detection and phase transitions  
At first I had goal tolerances that were too strict, so the robot occasionally hovered around the shelf or drop zone without switching phase. Increasing those tolerances slightly gave clean transitions without affecting accuracy.

### Visualization not matching pose  
Before final calibration, the robot appeared shifted on the map, which made debug impossible because the drawn position disagreed with the simulator. After recalibrating, the visual pose and real pose matched and the rest of the pipeline became much easier to tune.

---

# Final results

After all the calibrations, tuning, and testing, the robot is able to navigate the warehouse reliably: it reads the map, computes a safe path to the shelf, follows it smoothly, aligns, lifts, replans with a larger footprint, and returns to the drop zone without collisions. The planned and executed trajectories match closely in the visualization, and the return run feels noticeably safer thanks to the extra inflation and reduced speed.

Below is the final demonstration video:

[![Final result video](https://img.youtube.com/vi/aKST4S3FYyQ/0.jpg)](https://youtu.be/aKST4S3FYyQ)
