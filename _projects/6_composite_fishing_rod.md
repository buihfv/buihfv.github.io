---
layout: page
title: Analysis for Aramid-Hybrid CFRP Fishing Rod
description: Swapping the outermost CFRP ply for aramid raises impact energy absorption by 130% and turns brittle fragmentation into ductile deformation.
img: assets/img/project_fishing_rod.jpg
importance: 6
category: work
related_publications: false
---

**September 2025 – December 2025** · Fundamentals of Engineering Materials · Team of 4

## Overview

Showed in LS-DYNA simulations that replacing the outermost carbon-fibre (CFRP) ply of a tapered rod tube with aramid (AFRP) raises the energy absorbed in a steel-ball impact by 130% and changes the failure from brittle shattering to ductile deformation. Proposed this CFRP–AFRP hybrid layup, with a TiO₂ UV-protective coating on the aramid, so fishing rods stay reliable under strong sunlight, salt exposure and temperature swings.

## Motivation

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/rod_advantages.jpg' | relative_url }}" alt="Claimed advantages of the hybrid layup">
  <figcaption>What the hybrid is meant to buy: impact resistance, and a failure mode that does not throw fragments.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
A fishing rod asks more of CFRP than an aircraft part does. It needs high stiffness so casting energy transfers cleanly, and vibration damping so a faint bite can be felt, which is why rod makers choose higher-grade fibre than aerospace does.

The trade-off is that carbon fibre breaks all at once. Its strong carbon bonds leave no room for plastic deformation, so nothing absorbs an impact: the rod shatters and the fragments scatter. For the person holding it, that is more than a broken rod.
</div>
</div>

## Approach

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/rod_material_structure.jpg' | relative_url }}" alt="Cross-section of the hybrid layup, AFRP outside and CFRP inside">
  <figcaption>The hybrid differs from the baseline in one ply: the outermost becomes AFRP.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/rod_lsdyna_inputs.jpg' | relative_url }}" alt="LS-DYNA material property inputs for CFRP and AFRP">
  <figcaption>Material cards: CFRP from Toray T700S and prepreg data, AFRP from the DuPont Kevlar® 49 guide.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
The proposal was a hybrid layup: keep CFRP for stiffness, make the outermost ply aramid for toughness, and coat the aramid against UV, which it is vulnerable to.

- **Model.** A tapered hollow tube with six plies (`*PART_COMPOSITE`), using shell elements that capture bending well. The hybrid differs from the baseline in one ply: the outermost becomes AFRP.
- **Materials.** CFRP properties from the Toray T700S datasheet and Toray prepreg data; AFRP from DuPont's Kevlar® 49 technical guide. Failure follows the Chang–Chang criterion (fibre and matrix failure), and static strengths are raised by a factor of 1.3 for fast loading, following Jacob et al. (2004).
- **Impact.** A rigid ball strikes a tube fixed at both ends, with an eroding contact setting so that cracking and element removal are captured.
</div>
</div>

## Results & visualization

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/rod_absorbed_energy.jpg' | relative_url }}" alt="Absorbed energy, CFRP versus AFRP hybrid">
  <figcaption>Energy absorbed up to failure, integrated from the force–displacement curves: +130% for the hybrid.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**Impact.** The all-CFRP rod broke almost immediately and absorbed only a small share of the impact energy. The hybrid absorbed much more by deforming the aramid layer: **130% more impact energy**, measured as the area under the force–displacement curve up to failure.
</div>
</div>

<div class="media-row media-wide">
<div class="media-col">
<div class="media-pair">
<figure>
  <video controls playsinline preload="metadata" muted poster="{{ '/assets/img/rod_cfrp_fracture_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/rod_cfrp_fracture.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video.
  </video>
  <figcaption>CFRP baseline: brittle fragmentation.</figcaption>
</figure>
<figure>
  <video controls playsinline preload="metadata" muted poster="{{ '/assets/img/rod_afrp_fracture_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/rod_afrp_fracture.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video.
  </video>
  <figcaption>AFRP hybrid: ductile deformation, tube intact.</figcaption>
</figure>
</div>
<div class="media-pair" style="margin-top:0.6rem;">
<figure>
  <img src="{{ '/assets/img/rod_cfrp_fracture.jpg' | relative_url }}" alt="CFRP tube at the moment of fracture, fragments scattering">
  <figcaption>Moment of failure, CFRP.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/rod_afrp_fracture.jpg' | relative_url }}" alt="Hybrid tube deformed but unbroken at the same instant">
  <figcaption>Same instant, hybrid.</figcaption>
</figure>
</div>
</div>
<div class="media-text" markdown="1">
**Fracture.** In the CFRP model, elements at the contact point exceeded their failure strain and were removed in bulk: a crack spread instantly, the tube broke up and pieces flew off.

In the hybrid, elements were not removed at contact. The aramid dented and stretched, stopped cracks in the inner CFRP from spreading, and kept the tube intact. The two clips show the same impact on the two layups, at the same scale and time step.

For a rod held in the hand, that is the difference between a failure and an injury.
</div>
</div>

## Impacts

- One ply changed, two things improved: energy absorption and safety at failure.
- The obvious objection, that aramid is weak against UV, is answered by a transparent TiO₂ coating that scatters and absorbs UV before it reaches the fibre and deflects microcracks in the coating itself.
- The same idea applies wherever a stiff composite must survive impact in the field, not only to rods.

## Skills

LS-DYNA impact simulation · composite laminate design · CFRP/AFRP material selection
