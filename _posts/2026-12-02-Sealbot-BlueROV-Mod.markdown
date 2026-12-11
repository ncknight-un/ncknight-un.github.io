---
layout: post
title:  "Sealbot 2.0: Flow Detection and State Estimation using Whiskers"
date:   2026-12-02 09:00:00 -0600
video: Sealbot_ML_Intro_Vid.mp4
tags: Machine_Learning CNN LSTM Signals
---

Sealbot 2.0 is a custom embedded platform for the BlueROV to support data collection as a part of the 
Hartmann Laboratory: Sensory and Neural Systems Engineering (SeNSE) Lab (<a href="https://sense-lab.github.io/" target="_blank" rel="noopener noreferrer">SeNSE_Lab</a>).

This post covers the machine learning experiments and results from the Sealbot 2.0 data collected from Sepetember-December 2026. Varying results suggest that steady flow positional measurements and osciallations provide information on flow and vehicular movements. The design and fabrication of the custom sensor can be found at: (<a href="{% post_url 2026-09-01-Sealbot-BlueROV-Mod-Mechanical %}">Sealbot 2.0: Mechanical Setup</a>).

**Status.** The platform is built and has run three tests over the semester: replicating the ROV's IMU from the whiskers, predicting turn radius and speed, and classification for a positional object inducing flow disturbance in front of the ROV.

**GitHub Link:** <a href="https://github.com/ncknight-un/Ncknight_Sealbot_System_2026" target="_blank" rel="noopener noreferrer">
https://github.com/ncknight-un/Ncknight_Sealbot_System_2026
</a>

---

## Flow Sensing and Object Detection
### Data Collection

Currently, three main tests have been run, each asking what the whisker module can tell us about flow and object detection. 

1. **Replicating the IMU/Gyro from the whiskers.** Can the motion of the whisker tags reproduce what the ROV's IMU/Gyro measures? 
   * This test is important in telling us what information we can gather about flow velocity as the robot is moving through the water, and whether we can predict velocity information from it. 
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
    <h4>Detection Overlay - Whisker Tags</h4>
    <img src="/images/Sealbot_Tag_Overlay.png" alt="Cam View Overlay">
  </div>
</div>

<div class="project-gallery">
  <div class="gallery-item">
  <h4>Tag Visualization on Station PC</h4>
      <video autoplay loop muted playsinline controls>
      <source src="/images/whisker_vizualization.mp4" type="video/mp4">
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

### Tests:

#### Test 1: IMU Replication

Whisker movements and ROV IMU/gyro data were recorded in sync while driving straight and turning at varying speeds and radii, covering a range of accelerations and turn rates.

<!-- * **Recordings:** 75 clips (~50 min) over three days (10/22, 10/27, 10/29):
  * 35 straight-line (`L`)
  * 20 left (`CL`) and 20 right (`CR`) turns. Each direction has 5 free turns plus 5 clips at each of ~2.5, 5 and 7.5 m diameter, at varying speeds. -->
* **Predicted:** IMU (3 linear accelerations, 3 angular velocities) and depth, from whisker tag positions and rotations only. An LSTM reads a fixed 65-frame (1 s) window at each step.
* **Scored by:** RMSE on held-out recordings, with each output scaled by its training spread (1.0 = no better than the mean). Whole recordings are held out, balanced across motion types.

#### Test 2: Turn Radius and Speed

<!-- * **Recordings:** The `CL`/`CR` clips from Test 1 (5 per direction per diameter, plus 10 unlabeled free turns), with the `L` clips as the "straight" class. -->
* **Labels:** Direction and diameter were set per clip in post-processing (bagsync processor, see GitHub). Turn speed is the gyro heading rate averaged over the last 5 s (positive = left; right = clockwise).
* **Predicted:** From whisker tag data only: average turn rate (deg/s), direction (left/right/straight) and diameter. A recurrent network reads a rolling buffer of the last [32] frames ([0.5] s at 65 fps) and keeps only the newest prediction, as it would run live.
* **Scored by:** Held-out recordings. Turn rate is scored against always guessing the training mean. Direction and diameter are scored by balanced accuracy.

#### Test 3: Flow Obstruction

**Question:** Can the whisker array tell where an object sits in the flow?

* **Setup:** The ROV drove straight at max speed with an object mounted 6.5 cm upstream of the whiskers. That spot was chosen to give the most flow disturbance at this early stage, and it was the only distance tested.
* **Object:** A 3D-printed fin-shaped slab, aligned with the flow.
* **Angles:** -30°, 0° and +30° from the seal head's nose, set by a fin mount with fixed-angle holes.
* **Control:** The same drive with no fin mount.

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
    <h4>Positonal Fixture Diagram</h4>
    <img src="/images/sealbot_test_layout.png" alt="Test Setup">
  </div>
</div>

<br>

<!-- **Procedure for each recording**

1. Set the object to the angle for this run (or remove it for the no-object control).
2. Start the ROS bag on the station PC using ssh to the Jetson.
3. Drive in a straight line down the length of the pool for consistency in length and speed.
4. Post-Processing: Trim the start and end of each clip to remove setup motion. Clips in the dataset run from roughly 15 to 35 s. Use the rosbag parser available in the github for parsing rosbags. 

**Recordings**

- 103 recordings: 25 at -30°, 26 at 0°, 26 at +30° and 26 with no object. 1 data file from -30° was corrupted.
- Three recording sessions, told apart by the date in the file name: 30 recordings on 11/19/2026, 33 on 11/23/2026 and 40 on 12/01/2026. -->

---

##### Four Analysis Models 

All four models answer the same question: given whisker motion, which object angle (-30°, 0°, +30° or none) was in front of the head?

<div class="project-gallery">
  <div class="gallery-item">
    <h4>3.1 LSTM, Mixed Split</h4>
    <img src="/images/fig_3_1_lstm_mixed_split.png" alt="LSTM mixed split diagram">
  </div>

  <div class="gallery-item">
    <h4>3.2 LSTM, Hold-Out Session</h4>
    <img src="/images/fig_3_2_lstm_holdout_session.png" alt="LSTM hold-out diagram">
  </div>

  <div class="gallery-item">
    <h4>3.3 Stacked Spectrogram CNN</h4>
    <img src="/images/fig_3_3_stacked_spectrogram_cnn.png" alt="Stacked CNN diagram">
  </div>

  <div class="gallery-item">
    <h4>3.4 Shared-Encoder Pair CNN</h4>
    <img src="/images/fig_3_4_shared_encoder_pair_cnn.png" alt="Pair CNN diagram">
  </div>
</div>

* **3.1 and 3.2, LSTM:** reads a short window of whisker tag data frame by frame and remembers what came before. 3.1 shuffles recordings from all three days into train and test, so the model may recognize the day. 3.2 trains on two days and tests on the third.
* **3.3, stacked CNN:** turns each tag's motion into a spectrogram (frequency over time), stacks them as image channels, and a single CNN reads all tags at once. It uses only motion, with no resting positions.
* **3.4, pair CNN:** the right panel and the mirrored left panel go through the same encoder, and their features are joined. This lets the model compare the two sides, as the FFT result suggests it should.

---

### Results

#### Test 1: IMU/Gyro Replication

The whisker tags predicted the ROV's rotation well about two of its three axes (angular velocity y and z), but not its linear accelerations, where predictions stay near zero. This was in line with our hypothesis that we can use the whiskers to extract velocity information.

Angular velocity in the x direction (roll) was predicted poorly because the data contained very little roll motion. Pitch and heave matter more for our control, so collection focused on getting a wider range there.

  <div class="gallery-item">
    <h4>Predicted vs Measured Gryo Across All Held-Out Recordings (dashed = perfect)</h4>
    <img src="/images/gyro_scatter_test.png" alt="IMU prediction scatter">
  </div>

<div class="comparison-images">
  <figure>
    <h4>Predicted vs Measured on a Held-Out Straight-Line Clip</h4>
    <img src="/images/gyro_sub7_L_10_22.png" alt="IMU prediction over time L">
  </figure>

  <figure>
    <h4>Predicted vs Measured on a Held-Out Right-Turn Clip</h4>
    <img src="/images/gyro_sub3_CR_2p5C_10_29.png" alt="IMU prediction over time CR">
  </figure>
</div>

<br>

#### Test 2: Turn radius and speed

On held-out recordings, the model predicted the average turn rate well (skill 0.79, correlation 0.89, an error of 5.3 deg/s against 11.6 deg/s for guessing the mean) and called the turn direction correctly 97% of the time (balanced accuracy 96.7%, chance 33%). Circle diameter was right 82% of the time (chance 25%), with most errors confusing 7.5 m with 5 m circles.

The model settles on the typical turn rate for the direction and circle size it recognizes, and holds it steady. The measured turn rate rises and falls during a turn, but the prediction does not follow those swings. As a result, the fastest turns are underestimated, and the slow changes within a turn are missed.

<div class="gallery-item">
<h4>Turning Prediction Visualization</h4>
    <video autoplay loop muted playsinline controls>
    <source src="/images/sub2_CL_2p5C_10_29_26_Tagged_with_whiskers.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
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

<br>

These results suggest that where the whiskers settle during a turn carries information about the turn's direction and size. In other words, the whiskers' steady-state (zero-frequency) position tells us how the ROV is turning.

#### Test 3: Flow Obstruction Position

An object upstream shades one side of the whisker array, so the whiskers should behave differently for -30°, 0°, +30° and no object. Scores are balanced accuracy (chance is 25%) on whole recordings the model never trained on. Four tests were run in a fixed order: (1) LSTM on a mixed split, (2) LSTM holding out one session, (3) stacked spectrogram CNN, (4) shared-encoder pair CNN.

##### FFT Analysis

An FFT was run on the dataset before the model analysis, to see whether a particular frequency band in the whisker motion changes with the object angle. The power spectrum of each tag's motion was averaged over each panel (right: tags 1-6, left: tags 11-15, 17, 18) and compared with the no-object recordings. Tags whose detection pattern differed by session or label were removed, so the analysis cannot pick up which tags were visible instead of the flow signal.

<div class="gallery-item">
  <h4>Whisker Vibration Power vs No Object, by Panel and Angle</h4>
  <img src="/images/Test3_FFT_heatmap.png" alt="FFT heatmap">
</div>

<!-- <div class="gallery-item">
  <h4>Right-Minus-Left Vibration Power by Angle and Frequency Band</h4>
  <img src="/images/Test3_FFT_asymmetry.png" alt="FFT asymmetry">
</div> -->

<br>

The PLA slab is associated with more low-frequency vibration (about 0.5-5 Hz) in the whiskers on the side of the object. At -30° the left panel's low-frequency power rises, and at +30° the right panel's rises, though the +30° effect is weaker. 

<!-- 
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

*Negative = more power on the left panel. The sign flips from -30° to +30° in all three sessions, but the +30° effect is smaller and less consistent than the -30° effect. The recordings at each angle were made in blocks, so some of the difference may come from drift over a session.* -->

#### Test 3.1: LSTM, mixed split

Five inputs (IMU only as the control, tag positions, positions plus change, change only, and change only without detection flags) were each tested at three network sizes, eight window lengths (1-128 frames) and three seeds: 360 runs.

<div class="gallery-item">
  <h4>Accuracy vs Network Size</h4>
  <img src="/images/lstm_mixed_size_sweep_accuracy.png" alt="LSTM size sweep best">
</div>

<!-- <div class="project-gallery">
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
</div> -->

<br>

* **Positions score highest, up to 96%.** The model is reading where the whiskers *sit* in steady flow.
* **Change over time is near chance (25-30%).** How fast the whiskers move carries no usable angle information. That is why the next tests use frequency spectrograms, to look for oscillation periods.
* **The IMU is weak (about 32%).** This is expected, since the IMU does not sense flow directly.
* **Limit:** the split is mixed, so some of this may be session recognition. Test 3.2 checks it.

#### Test 3.2: LSTM, hold-out session

<div class="gallery-item">
  <h4>Accuracy on a Held-Out Session</h4>
  <img src="/images/lstm_holdout_size_sweep.png" alt="LSTM hold-out">
</div>

Each model was trained on two sessions and tested on the third, so it cannot learn what a particular day looks like. Whisker positions still classify the object angle well above chance (about 37-65% against 25% chance), but well below the 96% of the mixed split. Positions plus change are similar or slightly lower, and change only and the IMU stay at chance.

* **Positions carry the signal across days.** Even on a day it never saw, the model reads object angle from where the whiskers sit. This supports the object shifting the whiskers' resting positions in the flow, and part of the mixed-split score was day recognition.
* **Positions can also be an average of the oscillation point.** If the whiskers wobble around a point, positions capture where that point moves to, so the model may not need to pick up the oscillation itself. This fits the weak FFT signal and the change-only results.
* **Results vary by session:** 12/01 is best (about 60-65%), 11/23 improves with network size (37% to 58%), and 11/19 is lowest (about 43-50%).

*Limits: each point is the best window length, picked on the test session, so it is slightly optimistic.*

#### Test 3.3 & 3.4: Stacked spectrogram CNN vs Shared-encoder paired CNN

Using only whisker motion (no resting positions), the stacked CNN reached 43% on a mixed split and 36% on held-out sessions, with 12/01 near chance (30%). Motion carries some angle information, but a single network over all tags uses it poorly.

Comparing the right panel with the mirrored left panel raised the score to 68% on a mixed split and 49% on held-out sessions (40%, 59% and 48%), above chance on every held-out run. Motion alone, with no resting positions, comes close to the position-based LSTM on an unseen day, which supports the object changing how the whiskers move, not only where they rest.

<div class="gallery-item">
  <h4>Stacked CNN</h4>
  <img src="/images/cnn_test_comparison.png" alt="CNN Comparision">
</div>

<br> 

<div class="gallery-item">
<h4>Flow Obstruction Prediction Visualization</h4>
    <video autoplay loop muted playsinline controls>
    <source src="/images/sub2_30deg_6p6slab_11_23_2026_tagged_position.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>

<br>

The predictions appear to be more stable at the center portions of the testing sessions, suggesting that the setup may be more turbulent at the beginning and end of each trial beyond what was already cropped.

However, the CNN spectrograph method over a 4s window does provide potential that we can predict where an object is disturbing flow or inducing its own shedding vibrations in front of the whiskers. 
---

### Summary

* **Rotation, not acceleration:** the whiskers reproduced the ROV's pitch and yaw rates but not its linear accelerations.
* **Turns:** turn direction was 97% correct, diameter 82% and turn rate 0.89 correlation, mostly from where the whiskers settle.
* **Object position:** resting positions classified the object angle at up to 96% on mixed sessions and 37-65% on unseen days. The paired CNN reached 49% on unseen days from motion alone, against 25% chance.
* **Next:** more sessions and distances are needed to separate the flow signal from day-to-day drift.
