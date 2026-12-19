---
layout: page
title: Design and Fabrication of a Linear-Actuator Camera Tracking Slider
description: A camera slider machined from aluminium and driven by an Arduino-controlled motor, so every tracking shot moves the same way.
img: assets/img/project_camera_slider.jpg
importance: 8
category: work
related_publications: false
---

**March 2025 – June 2025** · Machine Production Practice

## Overview

Designed and built a camera slider: a camera rides along a rail, pushed by a motor that an Arduino controls. The frame was drawn in 3D CAD and machined from aluminium. The Arduino sets the motor's speed, direction and back-and-forth motion, so the camera moves smoothly and the same way every time.

## Motivation

A tracking shot needs slow, steady motion that can be repeated exactly. A hand cannot do that, but a motor can. The course also required the frame to be machined rather than bought, so every part had to be drawn precisely enough for the shop's machines to make it.

## Approach

<div class="media-row">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/slider_drawing.jpg' | relative_url }}" alt="Machining drawing of a bracket with its 3D model inset">
  <figcaption>One machined bracket: the 3D model, then the dimensioned drawing used to cut it.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**Frame.** The slider was first modelled in 3D CAD. It was then split into parts the available machines could make, and each part got a dimensioned drawing before any cutting. The rail, carriage and end blocks were machined from aluminium and joined with bolts, so one part can be remade and swapped without rebuilding everything.
</div>
</div>

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/slider_assembly.jpg' | relative_url }}" alt="Assembled slider on the bench next to the control laptop">
  <figcaption>The assembled slider: lead screw, carriage on linear rails, stepper motor at the far end.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/slider_arduino_wide.jpg' | relative_url }}" alt="Arduino board wired to a stepper driver and power supply">
  <figcaption>The Arduino Uno wired to the stepper driver, powered from a bench supply.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**Drive.** A stepper motor turns a lead screw, which moves the camera stage along two rails. A lead screw was chosen over a belt because a belt stretches and drifts over a long shot, while a screw brings the stage back to the same spot for the same number of motor steps.

**Control.** The Arduino sends commands to the motor through a stepper driver. It sets the speed, direction and back-and-forth motion, so every pass is identical and can be repeated as many times as a shot needs.
</div>
</div>

## Results & visualization

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/slider_motion_1_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/slider_motion_1.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video.
  </video>
  <figcaption>One full pass under Arduino control.</figcaption>
</figure>
<figure>
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/slider_motion_2_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/slider_motion_2.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video.
  </video>
  <figcaption>Back-and-forth pass with the camera mounted.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
The finished slider travels its full length under Arduino control and reverses at the end on its own, carrying a phone as the camera.
</div>
</div>

<div class="media-row media-wide">
<div class="media-col">
<div class="media-pair">
<figure>
  <img src="{{ '/assets/img/slider_camera_mount.jpg' | relative_url }}" alt="Camera mounted on the slider carriage">
  <figcaption>Camera on the carriage.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/slider_camera_mount2.jpg' | relative_url }}" alt="Slider with camera in front of the control laptop">
  <figcaption>Full setup, ready for a pass.</figcaption>
</figure>
</div>
</div>
<div class="media-text" markdown="1">
The phone sits on the carriage, and the Arduino is connected to a laptop for control.
</div>
</div>

## Impacts

- Took a part from 3D model to dimensioned drawing to a machined piece that fits the assembly. This is where CAD stops being a drawing and becomes manufacturing.
- Mechanism, electronics and code had to agree: the screw pitch, the motor's step angle and the delay in the Arduino code are one setting expressed three ways.

## Skills

3D CAD · technical drawing · aluminium machining · lead-screw and stepper drive selection · Arduino motor control
