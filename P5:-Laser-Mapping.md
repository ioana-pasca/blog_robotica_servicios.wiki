In [this](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping) exercise of the Mobile Robotics course, the main goal is to implement a probabilistic 2D occupancy map of an industrial hall using a differential-drive robot equipped with a laser scanner and odometry (HAL.getOdom).  
The robot must explore the environment, visit previously unknown areas and, while it moves, update a gridmap using a Bayesian sensor model with saturation to avoid excessive inertia in the probabilities.

<div align="center">
<img width="612" height="680" alt="image" src="https://github.com/user-attachments/assets/2628a3ba-ec5b-4705-9625-e567cf9fbee9" />
</div>

This project was developed on the [Unibotics](https://unibotics.org/) platform, which provides the simulation environment and the HAL/WebGUI tools necessary to control the robot, access odometry and laser data, and visualize the map in real time during the exploration.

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

---

# Laser acquisition and preprocessing

The main sensor used in this practice is the laser scanner. At each iteration of the control loop I read the laser using HAL and work with the array of distances. I discard invalid measurements outside the valid range of the sensor, and to reduce computation I only process one out of every few beams during the map update instead of using the full scan. In addition, I divide the laser into three angular sectors—front, left and right—from which I extract the minimum distance in each region. These values are later used both for safety (obstacle avoidance) and to adapt the robot’s speed depending on how close it is to nearby obstacles.

The laser has a narrow opening angle, so the axial geometry assumption from class is a good approximation: each beam is treated as a straight ray, and I do not model beam width or complex noise. The interesting part of the practice is not to implement a sophisticated sensor model, but to apply a consistent probabilistic update and see how the quality of the map depends on the pose estimation.

When there is no valid laser data (for example at startup) the robot stops and prints a warning, so the mapping does not run blindly without sensor information.

---

# Coordinate transformations

To update the gridmap I need to project each laser hit from the robot reference frame to the global map frame. I first read the robot pose from HAL.getOdom in world coordinates (x, y, yaw). For each valid laser beam, I compute the global angle by adding the robot’s yaw to the beam angle derived from its index, and then I obtain the hit point in world coordinates through basic trigonometry: the robot position plus the measured range in the direction of the beam. Once both the robot position and the hit point are known, I convert them into map coordinates (row, col) using WebGUI.poseToMap to obtain their corresponding indices in the occupancy grid.

Once I have the robot cell and the hit cell in the grid, I trace the whole ray between them using an integer Bresenham algorithm. This gives me the list of all cells crossed by the laser beam, in map indices. Those cells are then used in the Bayesian update step: all cells along the ray are treated as free, and the last one (the impact) is treated as occupied.

I also added bounds checks to ensure that both robot and hit cells fall inside the map dimensions. If the robot goes out of the map, the mapping is temporarily stopped to avoid indexing errors and the robot is safely stopped.

---

# Occupancy grid construction

The core of the exercise is the probabilistic occupancy grid. I represent the map internally with a 2D log-odds grid (floating point) that stores the belief about each cell being occupied or free, and a separate 2D grayscale map (8-bit) that is used only for visualization in WebGUI.

I start from a prior probability P0 = 0.5 (completely unknown). Instead of working directly with probabilities, I use the log-odds formulation: each cell stores the value L = log(p / (1 - p)), which encodes its occupancy probability in a numerically convenient way. When the beam ends in a cell, that cell receives a positive increment in its log-odds, and when a beam passes through a cell without hitting anything, that cell receives a negative increment that pushes it toward “free”.

The increments are derived from two sensor model parameters: the probability that a cell is occupied given a hit (P_OCC_HIT, around 0.7) and the probability that a cell is free along a ray (P_FREE_RAY, around 0.3). From these values I compute constant log-odds increments for occupied and free observations and apply them additively each time a new scan is processed.

Over time, repeated consistent observations push the log-odds toward strong beliefs, but I also include saturation limits so that they do not grow without bound. The values L_MIN and L_MAX clip the log-odds so that the resulting probabilities never become exactly 0 or 1, which avoids infinite inertia and keeps the map responsive to new evidence, exactly as we discussed in class.

Periodically, I recompute the visualization map by converting the log-odds grid back to probabilities and then to grayscale. Unknown cells, where the probability remains close to 0.5, appear as medium gray. Cells that are very likely free turn almost white, while cells that have accumulated strong evidence of being occupied appear dark. This separation makes it very easy to see how the map evolves during exploration.

I also wrote a small coverage function that estimates how much of the region of interest has already been observed (either as occupied or free). It is based on counting how many cells have a probability clearly different from 0.5 within the bounding box of all observed cells.

---

# Robot motion and exploration strategy

The robot does not just sit in place; it has to explore the whole hall to build a complete map. I combined two ideas: a local reactive controller for collision avoidance and basic motion, and a global heading selector inspired by frontier exploration.

The reactive controller works as follows. If the front laser sector detects an obstacle closer than a strict stop distance, the robot sets linear speed to zero and rotates strongly toward the side with more free space, based on the minimum distances measured on the left and right sectors. When the front distance is below a “slow” threshold but still safe, the robot reduces its forward speed to approach obstacles with more caution. Otherwise, it moves at a cruise speed. The angular velocity is mainly proportional to the heading error between the current yaw and a target yaw provided by the exploration strategy, with a small random perturbation added to avoid perfectly symmetric deadlocks and make the motion less deterministic.

On top of that, the exploration logic tries to push the robot toward unknown zones. Every few ticks, I recompute a desired heading by scanning a set of candidate directions around the robot, discretized into several angles. For each candidate heading, I cast a virtual ray using the current log-odds grid (not the real laser) and examine the cells along it in search of frontier cells, defined as unknown cells that have at least one clearly free neighbor. Each direction receives a score based on how many frontier cells it sees and how far along the ray they appear, and the direction with the highest score is chosen as the new exploration heading. If no direction obtains a positive score—for example, when the robot falls into a local minimum—I apply a forced “jump” in yaw (quarter turn, half turn, etc.) to break symmetry and escape.

This mechanism is not a full formal frontier exploration algorithm, but it approximates the idea: the robot tends to orient itself toward the boundary between known-free and unknown regions and, combined with the reactive controller, it eventually covers most of the hall.

---

# Map updating and visualization

The main loop runs at 20 Hz and, in each iteration, performs the following steps:

1. Read odometry (x, y, yaw) from HAL.getOdom.  
2. Read the laser scan and discard invalid measurements.  
3. Update the occupancy grid using the log-odds Bayesian model:
   - For each valid beam, compute the hit point.
   - Convert to map coordinates.
   - Use Bresenham to enumerate cells along the ray.
   - Decrease log-odds for all cells along the ray (free).
   - Increase log-odds for the last cell (occupied).
4. Recompute the desired exploration heading at a lower rate (every few ticks) using the frontier-based scoring.  
5. Compute linear and angular velocities based on heading error and safety distances.  
6. Send the velocity commands to HAL.  
7. Every few iterations, regenerate the grayscale map from the log-odds grid and send it to WebGUI with setUserMap.

Thanks to this, I can watch the map grow over time while the robot moves. Unknown areas gradually become light (free) or dark (occupied), and the overall structure of the environment emerges clearly after some time.

---

# Difficulties encountered

This practice had several tricky parts:

### Getting the Bayesian update right

At first it was tempting to simply paint occupied cells as black and free cells as white, but that ignores the probabilistic nature of the problem and the need to combine multiple noisy observations. Implementing the log-odds correctly, deriving the increments from the chosen probabilities and adding saturation limits took some care. A wrong sign in the increment or a missing saturation easily produced maps that “froze” or flipped over time.

### Frontier detection

Designing a lightweight frontier detector on top of the log-odds grid was not trivial. I needed a good definition of “unknown” based on the absolute value of log-odds and then check neighbors to confirm that there was at least one clearly free cell nearby. Tuning the thresholds so that frontiers were neither too dense nor too sparse required several tests.

### Balancing exploration and safety

The local controller and the global heading sometimes disagreed. For example, the frontier logic could suggest a direction that was not immediately reachable because of a nearby obstacle. The reactive layer usually solved it, but if the gains were too high the robot oscillated. Lowering the angular gain slightly and adding a bit of randomness made the movement more natural.

### Testing with noisier odometry (HAL.getOdom2 and HAL.getOdom3)

Following the teacher’s suggestion, I repeated the mapping experiment by replacing HAL.getOdom with HAL.getOdom2 and then HAL.getOdom3. With the noisier odometry sources, the robot pose is less accurate, and the same Bayesian update logic produces visibly worse maps:

- Walls appear thicker and slightly curved instead of straight.  
- Corners become rounded and misaligned.  
- Free areas close to obstacles accumulate conflicting evidence because the robot “thinks” it is in a slightly different place on each pass.

This test illustrates very clearly the sensitivity of mapping quality to localization accuracy: the sensor model and Bayes update are exactly the same, but the final map deteriorates when the pose is wrong.

---

# Final results

After fixing the details and tuning the parameters, the robot is able to wander around the industrial hall, avoid collisions and gradually build a coherent occupancy grid. The map shows the main walls and corridors clearly, with unknown regions shrinking as the exploration advances.

The Bayesian update with log-odds and saturation behaves as expected: areas repeatedly observed as free become bright, obstacles become dark, and unknown regions remain in a medium gray until enough evidence is collected. The frontier-based heading selection, combined with a simple reactive controller, is enough to make the robot cover most of the environment without getting stuck.

When switching to HAL.getOdom2 and HAL.getOdom3, the global structure of the environment is still visible, but the walls become thicker and less precise, confirming how important good localization is for mapping.

Overall, the practice helped me connect the theory of Bayes rule and log-odds mapping from class with an actual implementation running in simulation, and to see how exploration strategy and odometry noise directly affect the quality of the final map.

[![Final result video](https://img.youtube.com/vi/ajcL2QbJYzg/0.jpg)](https://youtu.be/ajcL2QbJYzg)
