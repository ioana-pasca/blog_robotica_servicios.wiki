In [this](https://jderobot.github.io/RoboticsAcademy/exercises/Drones/rescue_people) exercise of the Mobile Robotics course, the main goal is to develop a search and rescue strategy for a drone that can autonomously locate people and return to the starting point safely.

<div align="center">
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/a8dc3f25-a787-4d1b-8544-14ea0c0a45e2" />
</div>

This project was developed on the [Unibotics](https://unibotics.org/) platform, which provides the simulation environment and HAL/WebGUI interfaces to control the drone and visualize its sensors.

<div align="center">
<img width="970" height="250" alt="image" src="https://github.com/user-attachments/assets/60aae973-7296-46f0-ae56-cd8e383d4893" />
</div>

# Index
1. [GPS locations to drone](#gps-locations-to-drone)
2. [Face detection](#face-detection)
3. [Travel path](#travel-path)
4. [Program flow](#program-flow)
5. [Difficulties encountered](#difficulties-encountered)
6. [Final results](#final-results)

# GPS locations to drone

In this first part, I needed to convert the GPS coordinates of both the boat and the people to local map coordinates in meters, since the drone operates in a local Cartesian frame.  
To achieve this, I used the **UTM** library to convert latitude and longitude into Easting (E) and Northing (N) coordinates. Then, by calculating the differences between both positions, I obtained the target point for the drone in its local map.

- Boat coordinates: (40.2800556, -3.8176389)  
- People coordinates: (40.2797861, -3.8171611)

From these, the difference in UTM coordinates gives the relative displacement (goalX, goalY) that the drone must travel to reach the people.  
This transformation is essential to set the correct position commands during the rescue stage.

During testing, I also had to adjust the signs of the coordinates several times.  
Because the drone’s reference frame is oriented differently from the GPS axes, the people’s position relative to the boat actually corresponded to negative x and y directions.  
After several trials and debugging prints, I confirmed that the correct displacement from the boat to the people was along the -x and -y axes.

Here is a short video of the initial coordinate testing:

[failed_coordenates.webm](https://github.com/user-attachments/assets/3594f62a-6fd9-4d0f-9f9f-74714a825a59)

# Face detection

For the detection stage, I used the **Haar Cascade** classifier from OpenCV, available at  
`/resources/exercises/rescue_people/haarcascade_frontalface_default.xml`.  
This detector was applied mainly on the **ventral camera**, as it provides a clear top-down view of the area below the drone.

This part of the implementation required careful synchronization between movement and detection. Since image processing with Haar Cascades takes some time, I had to tune the control frequency (20 Hz) so the drone wouldn’t advance too quickly or skip frames while scanning. A small delay could easily make the drone move out of position before detection was completed.

Each frame is converted to grayscale to improve speed and reduce noise before detection.  
When a face is found, the current map position is logged only if two conditions are met:
1. Enough time has passed since the last detection (cooldown period).  
2. The detected position is far enough from previously stored detections (to avoid duplicates).

Every valid detection is converted back from local coordinates to GPS using UTM, and stored in a list of people found.  
At the end of the mission, the final GPS locations recorded were:

1. 40.279785, -3.817162  
2. 40.279830, -3.817211  
3. 40.279737, -3.817197  
4. 40.279739, -3.817239  
5. 40.279852, -3.817250  
6. 40.279689, -3.817154  

During development, I encountered two main problems related to the detection process and the simulation environment:

- **GPU performance:**  
  I couldn’t run the Docker container using multiple GPUs if I wanted to see the terminal output. Because of that, I had to run it with a single GPU, which made the simulation significantly. The image below shows how lagged it became during testing:

  https://github.com/user-attachments/assets/a31f6ec8-ab93-4e39-8263-b2b34462211c

- **Camera rotation:**  
  Another issue was that, without rotating the ventral camera image, the Haar Cascade classifier was unable to detect all faces in the scene. Like said in class, by adding periodic image rotation, the coverage improved drastically, and all people were detected correctly during the spiral search. Each time a face is detected de rotation stops while detecting the face at the right rotation.

# Travel path

The drone follows a three-stage flight plan: going to the rescue area, performing a spiral search, and returning home.

- **Takeoff and cruise:** The drone takes off to a fixed altitude of 5 meters (CRUISE_Z = 5.0) and moves toward the target coordinates using proportional position control.  
- **Spiral search:** Once it reaches the goal, it starts flying in a circular spiral around the center point. The spiral radius increases gradually, while the angular velocity decreases to maintain smooth motion. The function `spiral_step()` computes each new target point in this trajectory.  
- **Return home:** After detecting the maximum number of people or reaching the maximum search radius, the drone navigates back to its starting point and lands.

This continuous spiral movement ensures that the drone explores the area systematically while keeping both cameras active for detection.

# Program flow

The program operates as a **finite state machine**, where each state corresponds to a phase of the mission:

### State machine

Although the implementation uses a sequence of boolean flags rather than a formal FSM class, the program behaves as a finite state machine, transitioning through several mission phases:

1. **START** – The drone takes off and transitions to the rescue phase.  
2. **GO_RESCUE** – It flies toward the computed target coordinates (goalX, goalY).  
3. **SEE_FACES** – The spiral search starts, and the face detector is activated for both cameras.  
4. **RETURN_HOME** – After enough detections, the drone returns to its initial location.  
5. **LANDING** – Finally, it performs an automatic landing and ends the mission.

<div align="center">
<img width="200" height="700" alt="fsm" src="https://github.com/user-attachments/assets/7e9abdc8-9050-4f4b-ac65-886c3daa6198" />
</div>

Each iteration of the control loop continuously manages several key tasks. First, it updates the drone’s current position and sends new motion commands through HAL, either following the spiral trajectory or the return path to the base, depending on the current mission phase. At the same time, ventral camera is processed to detect faces in real time, applying the Haar Cascade classifier on each frame. Whenever a valid detection occurs, the corresponding position is logged and displayed on the interface. Finally, all visual feedback is rendered through WebGUI, showing both the frontal and ventral camera views side by side. This integrated loop ensures that motion control, perception, and visualization remain synchronized throughout the mission, allowing smooth operation and reliable detection even in dynamic situations.

The control loop runs at 20 Hz, providing a good balance between smooth movement, detection accuracy, and visualization refresh rate.

# Difficulties encountered

During the development of this practice, several technical and logical challenges had to be solved:

- **State transitions:**  
  Managing the mission flow through flags like SEE_FACES and RETURN_HOME sometimes caused overlapping transitions, leading to issues such as the drone not landing properly after the last detection. This was fixed by adding clear transition conditions and control flags (for example, landedOnce).

- **Duplicate detections:**  
  Avoiding repeated detections of the same person required checking the minimum distance between stored coordinates in UTM space. The distance threshold had to be tuned carefully to avoid false positives without losing valid detections.

- **Camera rotation control:**  
  Achieving a smooth ventral camera rotation required balancing the step angle and timing. Too fast, and the rotation became unstable; too slow, and detection coverage decreased. Finding a proper ratio between ANGLE_STEP_DEG and ROTATE_EVERY_TICKS was essential.

- **Performance limitations:**  
  Running the simulation in Docker with only one GPU significantly reduced frame rate. This made testing slower and forced me to optimize both detection frequency and visualization updates to maintain acceptable responsiveness.

# Final results

After several trials and fine-tuning, the drone was able to complete the full search and rescue cycle successfully.   It took off, reached the target area, performed the spiral search smoothly, detected all faces, and then returned home to land safely.

The Haar Cascade classifier provided reliable results once the ventral rotation mechanism was added, and the search spiral ensured that all zones were covered without overlaps. Despite the GPU performance limitation in Docker, the algorithm worked correctly and logged the GPS positions of all detected people as intended.

Below is a video showing the final execution:

[![Final result video](https://img.youtube.com/vi/Dp-lSgtmWLc/0.jpg)](https://youtu.be/Dp-lSgtmWLc)

This screenshot shows the final state of the program. Recording was not possible during execution because video capture consumes a large percentage of GPU resources, and with only a single GPU core available inside the Docker container, running both the simulation and recording simultaneously caused severe lag. For this reason, I present the final output as an image instead of a live recording.

<div align="center">
<img width="1313" height="494" alt="Screenshot from 2025-10-26 00-14-23" src="https://github.com/user-attachments/assets/515bea19-87b0-4629-8699-b043a18f0968" />
</div>
