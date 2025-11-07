In [this](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/autoparking/) exercise of the **Mobile Robotics** course, the main goal is to design and implement an autonomous parking system capable of detecting a free parking spot and performing the full parking maneuver without human intervention.

<div align="center">
<img width="475" height="196" alt="autoparking_image" src="https://github.com/user-attachments/assets/3a5e835c-9fcd-4023-9d39-472a9ebdca24" />
</div>

This project was developed on the [Unibotics](https://unibotics.org/) platform, which provides the simulation environment and HAL/WebGUI interfaces to control the autonomous car, visualize laser data, and monitor the vehicle’s behavior in real time.

<div align="center">
<img width="970" height="250" alt="unibotics_logo" src="https://github.com/user-attachments/assets/60aae973-7296-46f0-ae56-cd8e383d4893" />
</div>

# Index
1. [Parking spot detection](#parking-spot-detection)
2. [Parallel alignment during search](#parallel-alignment-during-search)
3. [Parking maneuver planning](#parking-maneuver-planning)
4. [Collision avoidance system](#collision-avoidance-system)
5. [Program flow](#program-flow)
6. [Difficulties encountered](#difficulties-encountered)
7. [Final results](#final-results)

# Parking spot detection

I started by using the right laser to estimate the distance to walls and parked cars while the vehicle moves at a constant search speed. The idea is simple but it needed some care: when the measured distance on the right suddenly grows, that usually means the beginning of a gap, when it falls back to the baseline, that is the end of the gap. While moving, I keep a running baseline of the typical right distance using a slow average so small dents and mirrors on cars don’t trigger false detections. Around the perpendicular direction of the right laser I take a small sector and use a median with a light filter to ignore outliers. With that, I accumulate traveled distance between entry and exit and only accept the gap if both depth and length pass the minimums I set.

The logic works as follows:
- When the measured distance suddenly **increases**, it indicates the beginning of a potential gap (“gap entry”).
- When the distance **drops back down**, it means the end of the gap (“gap exit”).
- The system keeps track of the **length and depth** of each detected gap and validates it only if it exceeds a minimum threshold (MIN_SLOT_LENGTH and MIN_SLOT_DEPTH).

The first version produced many false positives because the baseline moved too fast and the sector was too wide. After logging a few runs I reduced the sector width, limited the update rate of the baseline and forced gaps to be stable for several ticks before confirming entry or exit. With those changes, the gap detector became predictable and I could move on to the maneuver.

To make the detection more robust, the median of several laser rays around 90° (perpendicular to the right side) is used, filtering out noise and sudden reflections.  
An exponential average smooths the readings (BASE_ALPHA) so that small irregularities on nearby cars do not cause false detections.

Once a valid gap is found, the car stops and transitions to the maneuver phase.

# Parallel alignment during search

While I am scanning for a slot, the car needs to stay parallel to the row of cars and keep roughly one meter from the right side. If not, the gap measurement gets messy and I either under-estimate length or scrape too close to the obstacles. To keep the car tidy I split the right laser into a front slice and a rear slice. The difference between both slices tells me if the car is pointing slightly toward or away from the curb, and the average of the two slices gives the lateral offset from the desired distance. With two proportional terms I compute a small angular velocity that corrects both at once. I also clamp that correction so the car doesn’t zig-zag.

At the beginning I chose the wrong indices for the slices and the controller did the opposite of what I expected. I printed a few frames of the laser array and re-mapped the sectors until the sign of the error made sense. After that, the car tracked the lane in a calm way and the detector had clean data to work with.

[adjusting_parallel_alignment_.webm](https://github.com/user-attachments/assets/332d5338-a219-4c83-9078-445f1c874a9c)

# Parking maneuver planning

Once a valid gap is confirmed I switch to the parking sequence. I keep it simple and deterministic: first a short forward advance to place the rear axle where it needs to be for the reverse arc, then a strong reverse with steering to enter the slot, then a brief straight reverse to go deeper, a second reverse arc with the opposite steering to align parallel to the curb, and finally a small forward move to center and finish.

1. **Advance forward** a short distance to prepare for reversing into the slot.  
2. **First reverse arc** – the car steers sharply while moving backward to enter the gap.  
3. **Straight reverse** – once the car is partially inside, it straightens the wheels to continue reversing smoothly.  
4. **Second reverse arc and forward alignment** – the car turns the wheels in the opposite direction to align itself parallel to the curb, and finally moves slightly forward to center in the slot.

Each phase is governed by the distance I have actually traveled since the phase started, not by time. That avoids issues with frame rate. At the same time I check the front and rear lasers so if any minimum distance falls below a threshold I immediately stop the current phase and progress to the next one instead of risking a bump. Between phases I briefly set zero velocity to avoid dragging errors from one block to the next.

The maneuver ends when the car is centered and aligned with the curb, and all distances around the vehicle are within the safety limits.

In early tests I tried to tune the arcs only with steering speed and time and it was too inconsistent. Switching to distance traveled for the phase transitions gave me repeatability. The last detail was to keep the final forward alignment short, otherwise I tended to exit the slot a bit.

# Collision avoidance system

All the time, whether I am searching or parking, I watch the minimum distance in the front, right and rear. If any of those goes below a strict threshold, I stop immediately. When I am only searching and the front distance drops below one meter but stays above the strict stop, I progressively reduce speed so the approach feels smooth. If either side gets a bit too close, I blend in a small angular correction in the safe direction. These tiny corrections during the search phase helped me avoid awkward situations before the maneuver even started.

I had a bug at one point where I merged left distance from two different sensors and sometimes got an infinite value that disabled the correction. Once I explicitly handled empty slices and out-of-range readings, the safety layer behaved as expected

# Program flow

The program runs as a small state machine. I begin in SEARCHING and maintain parallel alignment while scanning. When the right distance indicates a possible entry and it stays like that for enough ticks, I mark the start and accumulate the length while I am inside the gap. After exit stays stable, I check if the length passes the minimum. If not, I keep searching. If yes, I stop, switch to MANEUVER and go through the five phases one after another, each one based on distance traveled and guarded by the safety thresholds. When the last forward alignment finishes or the front stop threshold triggers, I declare the parking done and stop the car. A small summary:

1. **SEARCHING** – The car drives forward, scanning for gaps using the right laser sensor.  
2. **IN_GAP** – Once a potential slot is detected, it measures the gap’s total length and depth.  
3. **MANEUVER** – If the gap is valid, the car stops searching and starts the parking sequence.  
4. **COMPLETED** – The vehicle stops once correctly parked.

I added a tiny cool-down between SEARCHING and MANEUVER to avoid the controller mixing the last search corrections with the first reverse command. That alone removed a lot of jitter when entering the slot.

All operations run at 50 Hz, ensuring fast and smooth reactions to changing sensor data.

# Difficulties encountered

Parallel alignment was the first headache. Picking the wrong indices on the right laser made the controller fight me, and I only noticed after plotting a few raw frames and writing down which angles corresponded to which indices. After fixing that mapping, the signs of the errors finally matched the intuition.

Gap detection stability took a while. The baseline drifted and I was detecting small recesses as gaps. Smoothing the baseline, using a median in the sector and requiring several consecutive confirmations before entry and exit made it reliable. I also discovered that the depth threshold needed to be compared both against an absolute minimum and against the baseline plus a margin, otherwise long shallow recesses passed the filter.

The maneuver parameters also needed patience. If the first reverse arc was too short I ended up too shallow and needed a huge second arc, if it was too long I touched the rear limit. I iterated in small steps and always looked at distances traveled rather than timing. The second arc and the final forward nudge were especially sensitive.

I initially computed phase progress using only the x coordinate and it failed whenever the car rotated. Switching to Euclidean distance between successive poses solved it and made phase transitions consistent regardless of heading.

Finally, I had a rare deadlock when a safety stop and a phase transition happened in the same iteration. I guarded the transitions so safety stops always win and the next phase starts cleanly on the following tick, not in the same one.

# Final results

With the alignment stable and the detector filtered, the car drives along the row at a constant pace, finds valid gaps and only commits when the length and depth are clearly over the thresholds. The maneuver then runs in five parts and the car ends up centered and parallel inside the slot. The safety layer did its job during all tests. When something was too close the car paused and either adjusted or ended the phase without contact. The loop runs fast enough to feel smooth and the logs show clean entries and exits for gaps, which made debugging much easier.

The following video shows the car performing the final parking:

[![Final result video](https://img.youtube.com/vi/k7WkCdcd3YI/0.jpg)](https://youtu.be/k7WkCdcd3YI)

And in this one the car performs parking with a lot of space available:

[![Example parking video](https://img.youtube.com/vi/0WPkCpmZk6s/0.jpg)](https://youtu.be/0WPkCpmZk6s)