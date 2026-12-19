---
layout: page
title: Definitive Screening Design for Stiffness-to-Mass Optimization of Frame–Web Plates
description: A 13-run definitive screening design shows that a tall rim cancels the penalty of a longer span, and points to a 6 mm rim and 130 mm span as the best in-range plate.
img: assets/img/project_dsd.jpg
importance: 2
category: work
related_publications: false
---

**October 2026 – November 2026** · Design of Experiments and Statistical Analysis

## Overview

A 13-run definitive screening design (DSD) on a 3D-printed frame–web plate, built to find which of six geometric factors control deflection relative to mass. Forward stepwise regression (AICc) selected two dominant factors, rim height and span length, and a strong interaction between them: a tall enough rim removes the penalty of a longer span. The best design inside the tested range is a 6 mm rim with a 130 mm span. Because that optimum sits on the edge of the design space, a follow-up 9-run DSD centred on it was designed, using a ridge-analysis path to set the direction.

## Motivation

A stiffer structure is usually a heavier one, so deflection alone cannot rank a light design against a heavy one. The response analysed here is **δ × m**, deflection (mm) times mass (g), which is small only when a plate is both stiff and light.

Six candidate factors at three levels would need 729 prints as a full factorial. A DSD covers all six at three levels in 13 prints and still lets quadratic and interaction terms be estimated, which is what makes it suitable when each run is a physical part.

## Experimental design

Rectangular plates were printed in PLA Basic on a Bambu Lab X1-series printer: a rim frame with a fixed web pattern of ten triangles, at 0.2 mm layer height in every run. Heights are measured from the print bed, thicknesses in the XY plane, and span length is the dimension along the supported direction.

<div style="max-width:520px; margin:1rem 0;" markdown="1">

| Factor | −1 | 0 | +1 |
|---|---|---|---|
| x₁ Rim height (mm) | 2 | 4 | 6 |
| x₂ Rim thickness (mm) | 2 | 4 | 6 |
| x₃ Web height (mm) | 2 | 4 | 6 |
| x₄ Web thickness (mm) | 2 | 4 | 6 |
| x₅ Span length (mm) | 130 | 150 | 170 |
| x₆ Width (mm) | 30 | 40 | 50 |

</div>

For six factors the DSD has 13 runs: six mirrored (fold-over) pairs plus one centre run. The geometry of every run was generated parametrically in Python and exported as STL, and the order in which the plates were measured was randomized.

<figure style="max-width:760px; margin:1.2rem auto;">
  <img src="{{ '/assets/img/dsd_structures.jpg' | relative_url }}" alt="The 13 printed plates laid side by side" style="width:100%;">
  <figcaption>The 13 printed plates, one per run (photo rotated 90°).</figcaption>
</figure>

<figure style="max-width:760px; margin:1.2rem auto;">
  <img src="{{ '/assets/img/dsd_designs.jpg' | relative_url }}" alt="Plan view of the 13 plate designs" style="width:100%;">
  <figcaption>Plan view of the 13 designs. In the panel titles, rh and rt are rim height and thickness, wh and wt are web height and thickness, L is span length and W is width, all in mm.</figcaption>
</figure>

## Measurement

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/dsd_setup.jpg' | relative_url }}" alt="Plate resting on two supports under a height gauge">
  <figcaption>Each plate rests on two fixed supports; a vertical height gauge reads the centre of the top rim.</figcaption>
</figure>
<div class="media-pair">
<figure>
  <img src="{{ '/assets/img/dsd_h1.jpg' | relative_url }}" alt="Height reading before loading">
  <figcaption>Initial height h₁.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/dsd_h2.jpg' | relative_url }}" alt="Height reading after loading">
  <figcaption>Height h₂ under the load.</figcaption>
</figure>
</div>
</div>
<div class="media-text" markdown="1">
**Deflection.** With the plate on the supports, the height of the centre of the top rim is read (h₁). A weight is placed at the centre and the same point is read again (h₂). The deflection is δ = h₁ − h₂, with every reading taken at the same reference on the rim.

**Response.** Changing the geometry also changes the material used, so δ alone would reward heavy plates. The response is y = δ × m (mm·g), smaller is better.
</div>
</div>

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/dsd_mass.jpg' | relative_url }}" alt="Plate on an electronic balance reading 16.91 g">
  <figcaption>Run 1 on the balance: 16.91 g.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**Mass.** Each plate was weighed on an electronic balance with 0.01 g resolution.

**Raw results.** y ranged from 0.244 mm·g (run 2) to 8.954 mm·g (run 9). Masses spanned 4.06 g to 16.91 g and deflections 0.02 mm to 1.48 mm, so the 13 designs differ widely in both.
</div>
</div>

<div style="max-width:560px; margin:1rem 0;" markdown="1">

| Run | δ (mm) | m (g) | δ × m (mm·g) |
|---|---|---|---|
| 1 | 0.10 | 16.91 | 1.691 |
| 2 | 0.02 | 12.20 | 0.244 |
| 3 | 0.03 | 10.90 | 0.327 |
| 4 | 0.08 | 10.80 | 0.864 |
| 5 | 0.16 | 10.81 | 1.730 |
| 6 | 0.06 | 10.99 | 0.659 |
| 7 | 0.10 | 4.06 | 0.406 |
| 8 | 0.82 | 6.44 | 5.281 |
| 9 | 1.48 | 6.05 | 8.954 |
| 10 | 0.26 | 7.42 | 1.929 |
| 11 | 0.45 | 7.25 | 3.263 |
| 12 | 0.10 | 9.86 | 0.986 |
| 13 | 0.12 | 9.60 | 1.152 |

</div>

## Modelling

Forward stepwise regression on y, selecting terms by AICc (n = 13). Candidates were added main effects first, then interactions and squares under strong heredity, then weak heredity; at each step the candidate most correlated with the residual was tried, kept if AICc fell and otherwise the stage ended.

AICc fell from 24.97 (constant only) to 21.76 with x₁, to 18.68 with x₅, and to 14.55 with the interaction x₁x₅. The next candidates, x₂, x₁² and x₄x₅, each raised AICc and were rejected. The final model is

**ŷ = 2.114 − 1.659 x₁ + 1.356 x₅ − 1.296 x₁x₅**

and explains about 80% of the variation in y (SSE 14.6 of 74.0).

The interaction is the main finding. The slope of y with respect to span length is 1.356 − 1.296 x₁, which is **2.65 with a 2 mm rim and 0.06 with a 6 mm rim**: a tall rim absorbs the extra deflection that a longer span would otherwise cause. A main-effects-only analysis would have missed this.

Because a DSD is only partially aliased among second-order terms, the x₁x₅ coefficient can carry some contribution from unselected interactions (correlation at most 0.5 with each of them), and there is no fully confounded pair.

## Optimization

The fitted surface is a saddle (the quadratic part has eigenvalues of ±0.648), and its stationary point, (x₁, x₅) = (1.05, −1.28), lies outside the design space. With only the x₁x₅ term in the quadratic part, the minimum inside the range must be at a corner:

| x₁ (rim height) | x₅ (span length) | Predicted y |
|---|---|---|
| +1 (6 mm) | −1 (130 mm) | **0.396** |
| +1 (6 mm) | +1 (170 mm) | 0.515 |
| −1 (2 mm) | −1 (130 mm) | 1.122 |
| −1 (2 mm) | +1 (170 mm) | 6.425 |

The best in-range design is therefore a **6 mm rim and a 130 mm span**. That corner is the same setting as run 2, the best measured plate, which gave 0.244 mm·g against the 0.396 predicted.

Since the optimum lies on the boundary, ridge analysis was used to choose where to look next. The ridge path moves mainly along x₁ and reaches the x₁ = +1 boundary at radius 1, beyond which the model predicts negative y, which is not physical. The model is therefore used for direction only. The follow-up is a 9-run DSD in the two active factors, centred on (6 mm, 130 mm) with the same steps of ±2 mm and ±20 mm, and the other four factors fixed at their centre values. It has not been printed yet.

## Findings and limitations

- **A tall rim cancels the span penalty.** Rim height decides whether a longer span costs performance, so the two factors cannot be tuned independently.
- **Webs are not automatically a win.** Web height and thickness were not selected. A web reduces deflection but adds mass, and the two effects appear to offset each other in δ × m. Spending material on the rim was more effective than on the web.
- **The response definition decides the answer.** δ / m rewards heavy designs and δ × m rewards light, stiff ones, so the same data can give opposite optima. The objective has to be fixed before the experiment.
- **The model is valid only inside the tested range.** Extending the ridge beyond the design space gives negative predictions, so out-of-range conditions need new experiments.
- **Limits of this dataset.** One run per setting and a single centre point, so pure error was not estimated. The best runs (δ = 0.02 and 0.03 mm) are close to the 0.01 mm gauge resolution. The web and width factors showed no clear effect here, which does not rule out effects that δ × m hides.

## Skills

Design of experiments (definitive screening designs, fold-over structure, partial aliasing) · regression with AICc and heredity rules · response-surface and ridge analysis · Python (design generation, parametric STL modelling with trimesh and shapely) · 3D printing and precision measurement
