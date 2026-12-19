---
layout: page
title: Multiple Linear Regression Analysis of Concrete Compressive Strength
description: Regression on 1,030 concrete mixes shows that Slag and Fly Ash contribute more as curing age grows, and that superplasticizer only helps in high-water mixes.
img: assets/img/project_concrete.jpg
importance: 1
category: work
related_publications: false
---

**December 2026**

## Overview

Multiple linear regression on the UCI Concrete Compressive Strength data (1,030 mixes, eight factors) to find which ingredients govern strength and whether their effects depend on one another. The final model keeps six main effects and three interactions (SP × Water, Slag × Age, Fly Ash × Age) and reaches an Adjusted R² of 0.683.

The effects are not fixed numbers. Slag's contribution rises from 0.071 to 0.191 MPa per kg between 3 and 365 days of curing, Fly Ash goes from −0.008 to 0.670 MPa per kg over the same span, and superplasticizer (SP) adds strength only in mixes with a lot of water. Including the interactions lowered the prediction error on unseen mixes from 10.9 to 9.8 MPa.

## Motivation

Compressive strength is the number that concrete design and quality control rest on, and it depends on the mix proportions and on how long the concrete has cured. The eight factors are entangled: SP is used so that less Water is needed, so the two move together, and comparing factors one at a time distorts their effects.

Multiple regression estimates each factor with the others held fixed, and it can test whether one factor's effect depends on another. The question was: **which factors significantly affect strength, and does their effect depend on the level of other factors?**

## Data and approach

The data are from Yeh (1998), [UCI Machine Learning Repository](https://doi.org/10.24432/C5PK67): 1,030 rows, each a mix measured at one curing age. The factors are Cement, Blast Furnace Slag, Fly Ash, Water, Superplasticizer, Coarse Aggregate and Fine Aggregate (kg/m³) and Age (1 to 365 days); strength ranges from 2.3 to 82.6 MPa with a mean of 35.8 MPa.

Four nested models were compared, with a hypothesis test deciding each step:

| Model | Terms | Adjusted R² | σ̂ (MPa) |
|---|---|---|---|
| A | 8 main effects | 0.6125 | 10.400 |
| B | A + 4 interactions | 0.6827 | 9.410 |
| C | B without Water × Cement | 0.6830 | 9.405 |
| D (final) | C without Coarse and Fine Aggregate | 0.6834 | 9.399 |

The four interactions were chosen from engineering reasoning: Water × Cement (the water–cement ratio), SP × Water (SP is meant to reduce water), and Slag × Age and Fly Ash × Age (both react slowly, so their contribution may grow with age).

## Results

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/conc_coef_modelA.jpg' | relative_url }}" alt="Bar chart of regression coefficients for the main-effects model">
  <figcaption>Model A coefficients (MPa per kg/m³). Age is left out of magnitude comparisons because its units differ.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**Main effects (model A).** The regression is significant overall (F₀ = 204.3, p < 0.001). Six of the eight factors are significant at α = 0.05; Coarse Aggregate (p = 0.055) and Fine Aggregate (p = 0.060) are not. Cement, Slag, Fly Ash, SP and Age raise strength and Water lowers it.

**Interactions (models B, C).** Adding the four interactions together improved the fit significantly (partial F₀ = 57.53, p < 0.001). Three were significant on their own. Water × Cement was not (p = 0.955): both Water and Cement matter, but their effects simply add. Dropping it left Adjusted R² essentially unchanged (0.6827 to 0.6830).

**Aggregates (model D).** Removing both aggregates together was not rejected (partial F₀ = 0.36, p = 0.70), so they add nothing once the interactions are in, and model D is the final model.
</div>
</div>

**Final model D**

ŷ = 39.12 + 0.1092 Cement + 0.0702 Slag − 0.0140 Fly Ash − 0.2682 Water − 2.2582 SP + 0.0773 Age + 0.01558 SP×Water + 0.00033 Slag×Age + 0.00187 Fly Ash×Age

With interactions, each factor's effect depends on the other variable. For example, the effect of Slag is 0.0702 + 0.00033 × Age, of Fly Ash is −0.0140 + 0.00187 × Age, and of SP is −2.2582 + 0.01558 × Water.

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/conc_slag_flyash.jpg' | relative_url }}" alt="Effect of Slag and Fly Ash per kg at five curing ages">
  <figcaption>Effect of 1 kg/m³ of Slag and of Fly Ash on strength at different ages.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/conc_sp_water.jpg' | relative_url }}" alt="Effect of SP per kg at five water contents">
  <figcaption>Effect of 1 kg/m³ of SP at different water contents.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**Slag and Fly Ash reward patience.** Slag's contribution grows about 2.7 times between 3 and 365 days. Fly Ash contributes almost nothing in the first week and 0.038 MPa per kg at 28 days, but 0.670 MPa per kg at a year. A comparison at 28 days alone would undervalue both, Fly Ash especially.

**SP depends on Water.** At 150 kg/m³ of water, SP adds close to nothing (0.079 MPa per kg); at 210 kg/m³ it adds 1.013. Adding SP to a low-water mix should not be expected to raise strength by itself.
</div>
</div>

## Validation and diagnostics

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/conc_pred_actual.jpg' | relative_url }}" alt="Predicted versus actual strength on the held-out test set">
  <figcaption>Model D on the held-out 20% (n = 206).</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
Models were fitted on 80% of the data (824 rows) and tested on the other 20% (206 rows). Because the same mix appears at several ages, a random split lets a mix sit in both sets and makes the test easier, so a second split kept each mix on one side only.

| Model | Random split RMSE (MPa) | Mix-wise split RMSE (MPa) |
|---|---|---|
| A | 10.447 | 10.909 |
| B | 9.486 | 9.841 |
| C | 9.483 | 9.837 |
| D | 9.463 | 9.832 |

The interaction models beat the main-effects model in both splits, so the gain is not an artefact of fitting. The expected error for a genuinely new mix is about 9.8 MPa.
</div>
</div>

Residuals are close to normal (normal probability plot near a straight line), the largest Cook's distance is 0.355 (below 1), so no single observation drives the fit, and the spread grows a little at higher fitted strength. The residuals do show a pattern against curing age:

<figure style="max-width:520px; margin:1rem 0;">
  <img src="{{ '/assets/img/conc_resid_age.jpg' | relative_url }}" alt="Residuals of model D against curing age" style="width:100%;">
  <figcaption>Residuals of model D against curing age: over-predicted at 3 days and near a year, under-predicted from about 14 to 91 days.</figcaption>
</figure>

## Limitations

- **A straight line in Age.** Strength rises quickly and then levels off, which a linear term cannot follow; a good part of the unexplained 31% of variance seems to come from here. In a preliminary check, adding Age² to the main-effects model raised Adjusted R² from 0.61 to 0.74, and Age³ to 0.80.
- **Observations are not independent.** The 1,030 rows come from 428 mixes, and 182 of them were measured at several ages, so residuals within a mix are correlated. Standard errors are probably too small and p-values optimistic.
- **Exploratory model selection.** Four interaction candidates were chosen by reasoning, and the other pairs among the 28 possible were not tested, so the findings are exploratory rather than confirmatory.
- **Scope.** The model holds within the mix ranges of this one study, and the data are observational, so it describes association and not cause.

Next steps would be a polynomial term for Age, a mixed-effects model with the mix as a random effect, and a designed experiment (factorial layout with replication) to test the interactions directly.

## Impacts

- Showed, with tests rather than intuition, that the factors cannot be ranked in isolation: the value of Slag, Fly Ash and SP depends on curing age and water content.
- Kept the claims within what the model supports by validating on held-out mixes and by separating mixes in the split.

## Skills

Multiple linear regression · ANOVA and partial F-tests · interaction modelling · residual diagnostics (Cook's distance, leverage, normal probability plots) · train/test validation with grouped splits
