---
layout: post
title:  "Sealbot 2.0: BlueROV Mod for Flow Detection and State Estimation using Whiskers"
date:   2026-12-02 09:00:00 -0600
video: Sealbot_drive.mp4
tags:  CAD Embedded_Systems ROS_2 Jetson_Orin 3D_Printing Machining
---

Sealbot 2.0 is a custom embedded platform for the BlueROV to support data collection as a part of the 
Hartmann Laboratory: Sensory and Neural Systems Engineering (SeNSE) Lab (<a href="https://sense-lab.github.io/" target="_blank" rel="noopener noreferrer">SeNSE_Lab</a>).

Sealbot 2.0 is designed to operate using **ROS 2**, utilizing **Ubuntu** and **Docker** to communicate across the station PC, a BlueROV Raspberry Pi, and a NVIDIA Jetson Orin Nano.

Prior work on this research, looking to create a model for detecting flow patterns using artificial whiskers in water was performed by Sayantani Bhattacharya. My approach builds off this concept by creating a more uniform robotics platform for better data collection and future onboard decision implementation. The design of the new perception system and onboard data collection can be found in the second half of this post. Sayantani's data collection methods can be found at (<a href="https://sayantanib.com/posts/rov/" target="_blank" rel="noopener noreferrer">Sealbot_1.0</a>)

The goal is to have the station PC host manual control of the ROV during data collection, where the whisker array positions are detected onboard by the NVIDIA Jetson Orin Nano. This separation of detection handoff to the onboard computer allows us to save the data internally for missions and significantly reduces bandwidth across the tether in comparison to Sayantani's prior research attempts. I designed this setup with the idea that future implementation may allow for real-time feedback control of motor commands given onboard flow pattern detections using an embedded ML framework. This post covers models and tests run over the course of my final semester at Northwestern University to get an early consensus on whether we can predict flow disturbances and robot movement for future feedback control.

**Status.** The platform is built and has run three tests over the semester: replicating the ROV's IMU from the whiskers, predicting turn radius and speed, and classification for flow disturbance of which side of the head a flow obstruction is on.

**GitHub Link:** <a href="https://github.com/ncknight-un/Ncknight_Sealbot_System_2026" target="_blank" rel="noopener noreferrer">
https://github.com/ncknight-un/Ncknight_Sealbot_System_2026
</a>

---

### Motivation & Background

- **Why flow sensing?** Seals detect hydrodynamic wakes with their whiskers, the lab theorizes that we can learn patterns in whisker oscillations to detect current flows and objects moving in front of the robot. This could allow for the potential of the robot to follow moving objects in the water by factoring out abnormalities in flow patterns. If successful, Sealbot 2.0 could be used as a bio-inspired alternative to vision in low-visibility water or close forms of sonar.
- **Why the BlueROV platform?** Repeatable, established platform for ROV use with existing system information publication using ROS (MAVLINK/MAVROS). 
- **What Sealbot 1.0 lacked:** Poor data collection and consistency, no onboard processing, limited repeatability, and poor ROV control.

---

### Project Requirements

<table width="100%">
  <thead>
    <tr>
      <th width="45%">Requirements</th>
      <th width="35%">Target</th>
      <th width="20%">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> Modular, removable attachment </td>
      <td align="center"> Minimal changes to existing ROV </td>
      <td align="center"> Passed </td> 
    </tr>
    <tr>
      <td> Waterproof Rating </td>
      <td align="center"> ~5 meters </td>
      <td align="center"> Passed </td>
    </tr>
    <tr>
      <td> Onboard Whisker Detection </td>
      <td align="center">  65 FPS </td>
      <td align="center"> Passed  </td>
    </tr>
    <tr>
      <td> Tether Bandwidth </td>
      <td align="center"> No Raw/Compressed Images Sent to Station </td>
      <td align="center"> Passed </td>
    </tr>
    <!-- <tr>
      <td> Time Sync Across PCs </td>
      <td align="center"> ~5-10ms offset </td>
      <td align="center"> In-Progress 🔄 </td> 
    </tr> -->
  </tbody>
</table>
 <!-- [✅ / 🔄 / ❌] -->


<hr style="border: none; height: 12px; background: #9e544e; border-radius: 6px; margin: 2rem 0;">

## Flow Sensing and Object Detection
### Data Collection

Currently, three main tests have been run, each asking what the whisker module can tell us about flow and object detection. 

1. **Replicating the IMU/Gyro from the whiskers.** Can the motion of the whisker tags reproduce what the ROV's IMU/Gyro measures? 
   * This test is important in telling us what information we can gather about flow velocity created by the robot itself.
2. **Turn radius, turn speed and direction.** Can the whiskers predict how the ROV is turning? 
   * This test is important in seeing if we can replicate control parameters such as turning speed and radius based on whisker feedback.
3. **Flow obstruction position.** If an object sits upstream of the head, can the whiskers tell which side it is on? 
   * This test is most important for future system control and object tracking.

<div class="project-gallery">
  <div class="gallery-item">
    <h4>Camera View of the Tags</h4>
    <img src="/images/Sealbot_Tag_NoOverlay.png" alt="Cam View">
  </div>

  <div class="gallery-item">
    <h4>Detection Overlay - Post Processing</h4>
    <img src="/images/Sealbot_Tag_Overlay.png" alt="Cam View Overlay">
  </div>

  <div class="gallery-item">
  <h4>Tag Visualization on Station PC</h4>
      <video autoplay loop muted playsinline controls>
      <source src="/images/Example_Whiskers3.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    </div>
</div>

---

### Data Collection Setup

* **Camera:** Alvium 1800 U-291 (monochrome, USB 3.0, 2.9 MP sensor) with an 8 mm lens, at full sensor resolution. Exposure [15 ms], gain [14].
* **Frame rate:** 65 fps.
* **Lighting:** custom onboard lights powered through the 5 V converter, at max PWM at 200,000 Hz.
* **Tags:** AprilTags of family [tag36h11], [8.5 mm], mounted on the silicone whisker array in the mask. The array has 18 tags in two mirror panels (right 1-9, left 10-18). Tags 0 and 20 sit on the head as the fixed reference.
* **ROV and IMU data:** the BlueROV's IMU is published through MAVROS at [100 Hz] and recorded alongside the camera images. Post-processing removes gravity and performs the AprilTag detection.

--- 
#### Test 1, IMU Replication

Data was collected by recording whisker movements and ROV IMU/gyro data, synchronized, while driving the robot at varying speeds, in straight lines and at varying turning radii. The mix of speeds and turn sizes covers a range of accelerations and turn rates for IMU/gyro prediction.

* **Recordings:** 75 clips, about 50 minutes in total, over three days (10/22, 10/27 and 10/29).
* **Motions:**
  * 35 straight-line clips (`L`).
  * 20 left-turn clips (`CL`) and 20 right-turn clips (`CR`). Each direction has 5 free-turn clips and 15 clips at approximately 2.5, 5 and 7.5 [m] circle diameter (5 per diameter), at varying speeds.
* **Predicted:** The ROV's IMU (3 linear accelerations and 3 angular velocities) and depth, from the whisker tag positions and rotations alone. A recurrent LSTM network with a fixed window of 65 frames (1s) reads a short window of tag data at every step.
* **Scored by:** RMSE on recordings held out of training, with each output scaled by its spread in the training data, so 1.0 means no better than predicting the mean. Recordings are split whole, balanced across motion types.

#### Test 2, Turn Radius and Speed

Data was collected by recording single full-circle turns, to the left and to the right, at different circle sizes, plus straight-line clips as a reference.

* **Recordings:** The left (`CL`) and right (`CR`) circle clips: 5 clips per direction at each of three approximate diameters (2.5, 5 and 7.5 m), plus 10 free-turn clips with no size label. The straight-line clips (`L`) are included as the "straight" class.
* **Direction:** Both (right = clockwise, left = counter-clockwise).
* **Labels:** The direction and approximate circle diameter were set for each clip in post-processing using the bagsync processor in the github. The turn speed is the ROV's measured heading rate averaged over the last 5 s, calculated from the gyro in post-processing (positive for left turns).
* **Predicted:** Three things at once, from the whisker tag data alone: the average turn rate (deg/s), the direction (left, right or straight) and the circle diameter. A recurrent network reads a rolling buffer of the last [32] frames ([0.5] s at 65 fps) and keeps only the newest prediction, as it would run live on the robot.
* **Scored by:** recordings held out of training, with turn rate scored by error against always guessing the training average, and direction and diameter scored by balanced accuracy.

#### Test 3, Flow Obstruction

The question: **can the whisker array tell where an object sits in the flow?** An object is placed upstream of the whisker array at a set angle to the head (-30°, 0° or +30°), and the whisker tags are recorded while the ROV drives past it. A no-object run at the same settings is the control.

Data was collected by driving in straight lines with a fixed obstacle at a specific angle, described in full below.

**Physical setup**

* **Flow and driving:** The ROV drove straight at max speed per trial with the flow obstruction object mounted in front of the whisker head.
* **The object:** a 3D-printed fin-shaped slab. It was placed 6.5 cm in front of the whiskers, in line with the direction of flow, to give the greatest flow disturbance for this early stage of the research. Only one distance was tested.
* **The angles:** the object was set at -30°, 0° and +30° from the nose of the seal head, positioned with a fin_mount with fixed angle mounting holes for exact angles.
* **No-object control:** Same drive pattern and speed with no fin mount in front of the whisker sensors.

<div class="project-gallery">
  <div class="gallery-item">
    <h4>Flow Disturbance Object Model</h4>
    <img src="/images/Sealbot_Test3_CAD.png" alt="Test setup CAD"> 
  </div>

  <div class="gallery-item">
    <h4>Flow Disturbance Object on Robot</h4>
    <img src="/images/Sealbot_Test3.jpg" alt="Test Setup"> 
  </div>

  <div class="gallery-item">
    <h4>Angle Diagram</h4>
    <img src="/images/sealbot_test_layout.png" alt="Test Setup">
  </div>
</div>

<br>

**Procedure for each recording**

1. Set the object to the angle for this run (or remove it for the no-object control).
2. Start the ROS bag on the station PC using ssh to the Jetson.
3. Drive in a straight line down the length of the pool for consistency in length and speed.
4. Post-Processing: Trim the start and end of each clip to remove setup motion. Clips in the dataset run from roughly 15 to 35 s. Use the rosbag parser available in the github for parsing rosbags. 

**Recordings**

- 103 recordings: 25 at -30°, 26 at 0°, 26 at +30° and 26 with no object. 1 data file from -30° was corrupted.
- Three recording sessions, told apart by the date in the file name: 30 recordings on 11/19/2026, 33 on 11/23/2026 and 40 on 12/01/2026.

##### Four Analysis Models 

All four models answer the same question: given whisker motion, which object angle (-30°, 0°, +30° or none) was in front of the head?

<div class="project-gallery">
  <div class="gallery-item">
    <h4>3.1 LSTM, Mixed Split</h4>
    <img src="/images/Test3p1_diagram.png" alt="LSTM mixed split diagram">
  </div>

  <div class="gallery-item">
    <h4>3.2 LSTM, Hold-Out Session</h4>
    <img src="/images/Test3p2_diagram.png" alt="LSTM hold-out diagram">
  </div>

  <div class="gallery-item">
    <h4>3.3 Stacked Spectrogram CNN</h4>
    <img src="/images/Test3p3_diagram.png" alt="Stacked CNN diagram">
  </div>

  <div class="gallery-item">
    <h4>3.4 Shared-Encoder Pair CNN</h4>
    <img src="/images/Test3p4_diagram.png" alt="Pair CNN diagram">
  </div>
</div>

* **3.1 and 3.2, LSTM:** reads a short window of whisker tag data frame by frame and remembers what came before. 3.1 shuffles recordings from all three days into train and test, so the model may recognize the day. 3.2 trains on two days and tests on the third.
* **3.3, stacked CNN:** turns each tag's motion into a spectrogram (frequency over time), stacks them as image channels, and a single CNN reads all tags at once. It uses only motion, with no resting positions.
* **3.4, pair CNN:** the right panel and the mirrored left panel go through the same encoder, and their features are joined. This lets the model compare the two sides, as the FFT result suggests it should.

---

### Results

#### Test 1: IMU/Gyro Replication

The whisker tags predicted the ROV's rotation well about two of its three axes (angular velocity y and z), but not its linear accelerations, where predictions stay near zero. Reading the robot's turning from whisker motion is a good sign for flow sensing, which is the goal of this project.

Angular velocity in the x direction (roll) was predicted poorly because the data contained very little roll motion. Pitch and heave matter more for our control, so collection focused on getting a wider range there.

<!-- TODO: add skill / correlation for angular velocity y and z, like Test 2 -->

  <div class="gallery-item">
    <h4>Predicted vs Measured Across All Held-Out Recordings (dashed = perfect)</h4>
    <img src="/images/Test1_LSTM32_scatter.png" alt="IMU prediction scatter">
  </div>

<div class="comparison-images">
  <figure>
    <h4>Predicted vs Measured on a Held-Out Straight-Line Clip</h4>
    <img src="/images/Test1_L_pred.png" alt="IMU prediction over time L">
  </figure>

  <figure>
    <h4>Predicted vs Measured on a Held-Out Right-Turn Clip</h4>
    <img src="/images/Test1_CR_pred.png" alt="IMU prediction over time CR">
  </figure>
</div>

<br>

#### Test 2: Turn radius and speed

On held-out recordings, the model predicted the average turn rate well (skill 0.79, correlation 0.89, an error of 5.3 deg/s against 11.6 deg/s for guessing the mean) and called the turn direction correctly 97% of the time (balanced accuracy 96.7%, chance 33%). Circle diameter was right 82% of the time (chance 25%), with most errors confusing 7.5 m with 5 m circles.

The model settles on the typical turn rate for the direction and circle size it recognizes, and holds it steady. The measured turn rate rises and falls during a turn, but the prediction does not follow those swings. As a result, the fastest turns are underestimated, and the slow changes within a turn are missed.

<div class="gallery-item">
  <h4>Predicted vs Measured Turn Rate (held-out recordings)</h4>
  <img src="/images/Test2_turn_pred.png" alt="Turn rate scatter">
</div>

<div class="comparison-images">
  <figure>
    <h4>Held-Out Straight-Line Clip: Turn Rate, Direction and Diameter Over Time</h4>
    <img src="/images/Test2_L_pred.png" alt="Turn Rate classification L">
  </figure>

  <figure>
    <h4>Held-Out Right-Turn Clip (5 m): Turn Rate, Direction and Diameter Over Time</h4>
    <img src="/images/Test2_CR_pred.png" alt="Turn Rate classification CR">
  </figure>
</div>

*Limits: the test set is 13 recordings from one random split. The straight clips come from different days than the 10/29 circles, so part of the straight-vs-turn call may be day recognition. The size and direction results within the 10/29 circles are the more convincing.*

This suggests the positions the whiskers settle into during a turn carry information about turn direction and size, which could later feed turn control.

#### Test 3: Flow Obstruction Position

An object upstream shades one side of the whisker array, so the whiskers should behave differently for -30°, 0°, +30° and no object. Scores are balanced accuracy (chance is 25%) on whole recordings the model never trained on. Four tests were run in a fixed order: (1) LSTM on a mixed split, (2) LSTM holding out one session, (3) stacked spectrogram CNN, (4) shared-encoder pair CNN.

##### FFT Analysis

An FFT was run on the dataset before the model analysis, to see whether a particular frequency band in the whisker motion changes with the object angle. The power spectrum of each tag's motion was averaged over each panel (right: tags 1-6, left: tags 11-15, 17, 18) and compared with the no-object recordings. Tags whose detection pattern differed by session or label were removed, so the analysis cannot pick up which tags were visible instead of the flow signal.

<div class="gallery-item">
  <h4>Whisker Vibration Power vs No Object, by Panel and Angle</h4>
  <img src="/images/Test3_FFT_heatmap.png" alt="FFT heatmap">
</div>

<div class="gallery-item">
  <h4>Right-Minus-Left Vibration Power by Angle and Frequency Band</h4>
  <img src="/images/Test3_FFT_asymmetry.png" alt="FFT asymmetry">
</div>

<br>

The PLA slab is associated with more low-frequency vibration (about 0.5-5 Hz) in the whiskers on the side of the object. At -30° the left panel's low-frequency power rises, and at +30° the right panel's rises, though the +30° effect is weaker. There are no sharp peaks, so the signal is broadband and not a regular vortex-shedding frequency. At higher frequencies the object reduces vibration compared with no object.

<table width="100%">
  <thead>
    <tr>
      <th width="28%">Right-minus-left power, 0.5-2 Hz</th>
      <th width="18%" align="center">-30°</th>
      <th width="18%" align="center">0°</th>
      <th width="18%" align="center">+30°</th>
      <th width="18%" align="center">none</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> All sessions </td>
      <td align="center"> -0.17 </td>
      <td align="center"> -0.02 </td>
      <td align="center"> +0.06 </td>
      <td align="center"> -0.03 </td>
    </tr>
    <tr>
      <td> 11/19 </td>
      <td align="center"> -0.21 </td>
      <td align="center"> -0.01 </td>
      <td align="center"> +0.15 </td>
      <td align="center"> -0.04 </td>
    </tr>
    <tr>
      <td> 11/23 </td>
      <td align="center"> -0.21 </td>
      <td align="center"> +0.01 </td>
      <td align="center"> +0.03 </td>
      <td align="center"> -0.01 </td>
    </tr>
    <tr>
      <td> 12/01 </td>
      <td align="center"> -0.11 </td>
      <td align="center"> -0.06 </td>
      <td align="center"> +0.01 </td>
      <td align="center"> -0.04 </td>
    </tr>
  </tbody>
</table>

*Negative = more power on the left panel. The sign flips from -30° to +30° in all three sessions, but the +30° effect is smaller and less consistent than the -30° effect. The recordings at each angle were made in blocks, so some of the difference may come from drift over a session.*

##### Test 3.1: LSTM, mixed split

Five inputs (IMU only as the control, tag positions, positions plus change, change only, and change only without detection flags) were each tested at three network sizes, eight window lengths (1-128 frames) and three seeds: 360 runs.

<div class="gallery-item">
  <h4>Accuracy vs Network Size</h4>
  <img src="/images/lstm_mixed_size_sweep_accuracy.png" alt="LSTM size sweep best">
</div>

<div class="project-gallery">
  <div class="gallery-item">
    <h4>Accuracy vs Window Length - sz 8 </h4>
    <img src="/images/Test3p1_LSTM8.png" alt="LSTM window sweep 8">
  </div>

  <div class="gallery-item">
    <h4>Accuracy vs Window Length - sz 32 </h4>
    <img src="/images/Test3p1_LSTM32.png" alt="LSTM window sweep 32">
  </div>

  <div class="gallery-item">
    <h4>Accuracy vs Window Length - sz 128 </h4>
    <img src="/images/Test3p1_LSTM128.png" alt="LSTM window sweep 128">
  </div>
</div>

<br>

* **Positions score highest, up to 96%.** The model is reading where the whiskers *sit* in steady flow.
* **Change over time is near chance (25-30%).** How fast the whiskers move carries no usable angle information. That is why the next tests use frequency spectrograms, to look for oscillation periods.
* **The IMU is weak (about 32%).** This is expected, since the IMU does not sense flow directly.
* **Limit:** the split is mixed, so some of this may be session recognition. Test 3.2 checks it.

##### Test 3.2: LSTM, hold-out session

<div class="gallery-item">
  <h4>Accuracy on a Held-Out Session</h4>
  <img src="/images/lstm_holdout_size_sweep.png" alt="LSTM hold-out">
</div>

Each model was trained on two sessions and tested on the third, so it cannot learn what a particular day looks like. Whisker positions still classify the object angle well above chance (about 37-65% against 25% chance), but well below the 96% of the mixed split. Positions plus change are similar or slightly lower, and change only and the IMU stay at chance.

* **Positions carry the signal across days.** Even on a day it never saw, the model reads object angle from where the whiskers sit. This supports the object shifting the whiskers' resting positions in the flow, and part of the mixed-split score was day recognition.
* **Positions can also be an average of the oscillation point.** If the whiskers wobble around a point, positions capture where that point moves to, so the model may not need to pick up the oscillation itself. This fits the weak FFT signal and the change-only results.
* **Results vary by session:** 12/01 is best (about 60-65%), 11/23 improves with network size (37% to 58%), and 11/19 is lowest (about 43-50%).

*Limits: each point is the best window length, picked on the test session, so it is slightly optimistic.*

##### Test 3.3: Stacked spectrogram CNN

<div class="gallery-item">
  <h4>Stacked CNN</h4>
  <img src="/images/cnn_stacked_results.png" alt="Stacked CNN">
</div>

<br>

Using only whisker motion (no resting positions), the stacked CNN reached 43% on a mixed split and 36% on held-out sessions, with 12/01 near chance (30%). Motion carries some angle information, but a single network over all tags uses it poorly.

##### Test 3.4: Shared-encoder pair CNN

<div class="gallery-item">
  <h4>Pair CNN</h4>
  <img src="/images/cnn_pair_results.png" alt="Pair CNN">
</div>

<br>

Comparing the right panel with the mirrored left panel raised the score to 68% on a mixed split and 49% on held-out sessions (40%, 59% and 48%), above chance on every held-out run. Motion alone, with no resting positions, comes close to the position-based LSTM on an unseen day, which supports the object changing how the whiskers move, not only where they rest.

*Limits: three seeds per condition, and individual runs range from 37% to 69% on held-out sessions. Each held-out test is one day of 30-40 recordings.*

### Summary

- **Shown:** whisker data classifies object angle well above chance (25%). Positions reach up to 96% on a mixed split. On a session the model never saw, positions give about 40-65% and the pair CNN, using motion only, about 49%. Low-frequency vibration is also higher on the object's side, mirrored in all three sessions.

- **Not shown:** that the signal is flow and not setup. Held-out accuracy is well below the mixed-split accuracy, so part of the early score was day recognition. 

- **Not supported:** regular/significant vortex shedding picked up by whiskers. No sharp frequency peaks / Dull broad low frequency band.


<hr style="border: none; height: 12px; background: #9e544e; border-radius: 6px; margin: 2rem 0;">

## Testing Apparatus Design and Bringup

### System Architecture

Sealbot 2.0 system architecture consists of a station PC, the BlueROV Raspberry Pi, and an embedded Jetson Orin Nano. The Station PC utilizes Docker to run ROS2 Humble with CycloneDDS for data sharing with the onboard Jetson to create verification visuals during data collection. The Jetson Orin Nano is running Ubuntu 22.04 with ROS2 Humble in order to operate the existing ROS2 VimbaX package for the Alvium ML camera used in tag detection. The PC will be responsible for operating the service client during testing for camera bringup, PWM light management, BlueROV sensor MAVROS data publication, and ROS bag collection.

<div class="gallery-item">
  <h4>System Architecture Diagram</h4>
  <img src="/images/sealbot_arch_clean.svg" alt="System Architecture">
</div>

<div class="gallery-item">
  <h4>Embedded Attachment Circuit Diagram</h4>
  <img src="/images/Sealbot_Circuit_v4.svg" alt="Circuit Diagram">
</div>

---

### Software & Embedded Design

- The system runs **Ubuntu 22.04 LTS** with **ROS 2 Humble** on a **Jetson Orin Nano**.
- Control logic is implemented using **ROS 2 nodes** that manage camera bringup, time synchronization, and whisker array detection.
- **Station PC:** [Ubuntu 24.04 LTS, ROS2 Humble, Docker]
- **Jetson Orin Nano:** [Ubuntu 22.04, ROS2 Humble]
- **Networking:** [DDS - Cyclone DDS, ROS_DOMAIN_ID - 16, static IPs - 192.168.2.0/24 (BlueROV)]
<!-- - **Time synchronization:** [ Plan to use chrony for Time Sync] -->

**Key ROS 2 Nodes / Topics:**

<table width="100%">
  <thead>
    <tr>
      <th width="25%" align="center">Node</th>
      <th width="25%" align="center">Runs On</th>
      <th width="25%" align="center">Publishes</th>
      <th width="25%" align="center">Subscribes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"> Camera Bringup</td>
      <td align="center"> Jetson Orin Nano </td>
      <td align="center"> Camera Info/Image Raw </td>
      <td align="center"> None </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"> Apriltag Bringup</td>
      <td align="center"> Jetson Orin Nano </td>
      <td align="center"> April Tag Detections</td>
      <td align="center"> Camera Image Raw </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"> Whisker Visualization</td>
      <td align="center"> PC Station </td>
      <td align="center"> Marker Arrays </td>
      <td align="center"> April Tag Detections </td>
    </tr>
  </tbody>
</table>

--- 

### Hardware Overview

<table width="100%">
  <thead>
    <tr>
      <th width="25%">Component</th>
      <th width="45%">Model</th>
      <th width="30%">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> ROV </td>
      <td align="center"> BlueROV2 </td>
      <td align="center"> Base Platform </td> 
    </tr>
    <tr>
      <td> Onboard Compute </td>
      <td align="center"> NVIDIA Jetson Orin Nano </td>
      <td align="center"> Onboard Detection, Data Logging </td>
    </tr>
    <tr>
      <td> Camera </td>
      <td align="center"> Alvium 1800 U-291m USB 3.0 2.9MP, Monochrome </td>
      <td align="center"> Whisker Tag Tracking </td>
    </tr>
    <tr>
      <td> Lens / Optics </td>
      <td align="center"> 8MM MegaPixel Fixed Focal Length Lens </td>
      <td align="center"> Working Distance Focus</td>
    </tr>
    <tr>
      <td> Power </td>
      <td align="center"> 4S 14.8V Lithium Ion Battery (2200 mAh) </td>
      <td align="center"> Onboard Jetson/lights power source </td> 
    </tr>
      <tr>
      <td> Jetson/Camera Enclosure </td>
      <td align="center"> Machined Aluminum + Optical Dome </td>
      <td align="center"> Waterproofing + Light Control </td> 
    </tr>
  </tbody>
</table>

---

### Sealbot 2.0 Physical Assembly

- The Sealbot 2.0 embedded assembly is housed on a BlueROV Payload Skid. This attaches to the BlueROV main housing via 4 stainless steel bolts. The onboard Jetson and Camera attachment housing in the custom aluminum housing is connected via a single waterproof ethernet cable which plugs directly into ethernet switch housed in the BlueROV main housing cylinder. 
  - This aligns with the project constraint to be as minimally invasive to the existing blue ROV as possible. 

- The Embedded System in the custom housing contains a Lithium Ion Battery to power the Jetson, onboard lights, and Alvium camera. The chamber contains a 12V DC-DC converter to supply a steady voltage to the Jetson during operation and another 5V DC-DC converter to separately power the onboard lights.

- In between the camera sensor and the april tags, an optical dome is positioned at the interface of the aluminum tube and the head. This acts as a secondary failsafe in case a leak does occur at the whisker array interface. Due to the head being the only non aluminum interface, I chose to add this failsafe in because of the silicon whisker arrays designed by the SeNSE Lab that get placed in the mask. 

<div class="project-gallery">
  <div class="gallery-item">
    <h4>ROV Assembly with Sealbot 2.0 Mod</h4>
    <img src="/images/rov_assembled.jpeg" alt="ROV Assembly">
  </div>

  <div class="gallery-item">
    <h4>Embedded Jetson/Camera Assembly</h4>
    <img src="/images/embed_assem.jpeg" alt="Embedded Assembly">
  </div>

  <div class="gallery-item">
    <h4>Optical Dome Leak Failsafe</h4>
    <img src="/images/sealbot_dome_view.jpeg" alt="ROV Assembly">
  </div>

  <div class="gallery-item">
    <h4>Interior Head Tag Assembly</h4>
    <img src="/images/sealbot_tag_head.jpeg" alt="ROV Assembly">
  </div>
</div>

---

### BlueROV Modification CAD Design

- Developed layout for embedded detection and camera optics optimization using an Alvium USB 3.0 camera and NVIDIA Jetson Orin Nano computer prior to starting build.

<div class="project-gallery">

  <div class="gallery-item">
    <h4>Simulated Full Assembly Front-View</h4>
    <img src="/images/sealbot_cad_frontview.jpeg" alt="Full Front View">
  </div>

  <div class="gallery-item">
    <h4>Simulated Full Assembly Side-View</h4>
    <img src="/images/sealbot_cad_sideview.jpeg" alt="Full Side View">
  </div>

  <div class="gallery-item">
    <h4>Simulated Capsule View</h4>
    <img src="/images/sealbot_capsule.jpeg" alt="Capsule View">
  </div>

  <div class="gallery-item">
    <h4>Simulated Internal Capsule View</h4>
    <img src="/images/sealbot_internals.jpeg" alt="Internal Capsule View">
  </div>

  <div class="gallery-item">
    <h4>Simulated Array Optical View</h4>
    <img src="/images/rov_cad_optical_view.JPG" alt="Sim View">
  </div>
</div>

--- 

### Machined Components for Waterproof Seal & Water Testing
- Initial waterproof testing using 3D-printed parts proved to be insufficient. As a result, I machined my own waterproof components to correctly seal the whisker array and embedded system. 
  - Due to the complexity of the headpiece and its non-planar shape, I coated the part in resin epoxy to improve its water impermeability for layer line leaks. 
  - The system is also designed so that if the front mask fails and floods, the embedded computer and camera are completely enclosed by aluminum machined parts, with an optical dome separating them from the whisker array mask, so that the second inner chamber will not flood. 


<div class="project-gallery">

  <div class="gallery-item">
    <h4>3D Interface Parts - Water Test</h4>
    <img src="/images/water_testing_nm_parts.jpeg" alt="Water Test NM 1">
  </div>

  <div class="gallery-item">
    <h4>3D Interface Parts - Water Test</h4>
    <img src="/images/water_testing_nm_parts_2.jpeg" alt="Water Test NM 2">
  </div>

  <div class="gallery-item">
    <h4>Machined Parts - Water Test</h4>
    <img src="/images/water_testing_2.jpeg" alt="Water Test 2">
  </div>
</div>

---

### Buoyancy Validation

- Initial tests have been performed for systemic buoyancy and locomotion with the embedded attachment.
- Weights were added to the BlueROV Payload Skid, so that no changes are made to the existing ROV.

<div class="project-gallery">

  <div class="gallery-item">
    <h4>ROV Buoyancy Test - Sideview</h4>
    <img src="/images/sealbot_bouy_view.jpeg" alt="Buoy Side View">
  </div>

</div>

---

### Skills Improved

- CAD design for modular, waterproof underwater attachments
- Machining (mill/lathe) and 3D printing
- ROS 2 across multiple computers with Docker and Ubuntu
- Embedded CV on the Jetson Orin Nano
- Time synchronization and bandwidth-aware system design
- Time-series machine learning (LSTM, spectrogram CNNs) and honest validation across recording sessions

---
<!-- 
### Challenges & Lessons Learned

- **Waterproofing:** [What failed, how you diagnosed it, what fixed it (e.g., epoxy coating, machining)]
- **Cross-machine ROS 2 comms:** [Docker networking, DDS discovery, latency issues]
- **Buoyancy/stability:** [what surprised you]
- **Designing around shared equipment:** [constraints and tradeoffs]

--- -->

<!-- ### Key Takeaway

[2-3 sentences: what the platform enables, the biggest thing you learned, and where it's headed.]

--- -->

### Acknowledgments

- Hartmann Lab (SeNSE Lab), Northwestern University
- Sayantani Bhattacharya for Sealbot 1.0
- Mathew Elwin, Project Advisor