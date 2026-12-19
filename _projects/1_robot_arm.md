---
layout: page
title: Automated Robotic Arm Teleoperation System
description: A motion-driven robotic arm that takes over the repetitive parts of lab work through real-time teleoperation.
img: assets/img/project_robot_arm.jpg
importance: 5
category: work
related_publications: false
---

**March 2026 – June 2026**

## Overview

Built a robotic arm that a person can control remotely in real time, to take over repetitive lab work. Instead of hand-coding the motor control, the system uses the LeRobot package, which made the control and teleoperation code much simpler.

## Motivation

A lot of lab work is neither hard nor interesting: the same pipetting, the same sample transfer, the same fixture adjustment, repeated until the run is done. It wastes a researcher's time and causes mistakes, but it is too varied to justify a purpose-built machine. A general-purpose arm that a person can drive remotely, and that can later learn from those demonstrations, is the middle path.

## Approach

- **Mechanics.** The arm was designed in Autodesk Inventor and 3D printed, so the shape can be changed between versions at almost no cost.
- **Control.** Motor control and teleoperation are built on the LeRobot package instead of hand-written code for each joint. This removed a lot of custom code and made the remote control usable by someone who did not write it.
- **Vision.** Computer vision gives the visual feedback that makes remote operation practical, running on Linux next to the control software.

## Results & visualization

<div class="project-video">
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/project_robot_arm_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/robot_arm_teleop.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video.
  </video>
</div>
<div class="caption">
  Teleoperating the arm: the leader arm on the right drives the follower on the left in real time.
</div>

- Real-time teleoperation works end to end.

## Impacts

- Replaced hard-coded motor control with the LeRobot package, which simplified the control and teleoperation code.

## Skills

LeRobot · computer vision · Linux · Python · Autodesk Inventor · 3D printing
