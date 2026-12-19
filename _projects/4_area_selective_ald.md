---
layout: page
title: Computational Pre-Screening for Area-Selective ALD
description: DFT adsorption energies that separate a working inhibitor–substrate pair from a failing one before anyone runs a deposition.
img: assets/img/project_asald.jpg
importance: 4
category: work
related_publications: false
---

**March 2026 – June 2026** · Manufacturing Process · Top 5 report, selected for class presentation

## Overview

Studied area-selective ALD (AS-ALD), a way to form patterns by depositing only where wanted instead of etching afterwards, which avoids the edge-placement errors that limit etching of 3D transistors. Proposed using VASP calculations to screen substrate–inhibitor pairs before any experiment, to save time and cost. As a test case, acetylacetone (Hacac) sticks to hydroxylated Al₂O₃ but not to hydroxylated SiO₂.

## Motivation

<div class="media-row">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/ald_nonuniform.jpg' | relative_url }}" alt="Poor step coverage and metal filling in a trench">
  <figcaption>Line-of-sight deposition leaves a trench sidewall thin and the fill voided.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
As transistors moved from flat (planar) to FinFET to GAAFET designs, a thin insulating layer, one to five nanometres thick, has to coat every face of a narrow 3D channel. PVD cannot coat sidewalls because it deposits in a straight line, so coverage gets worse where the structure is tallest and the fill leaves voids. CVD reaches further but needs temperatures above 700 °C, which damages the device.
</div>
</div>

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/ald_process.jpg' | relative_url }}" alt="Four-step ALD cycle">
  <figcaption>One ALD cycle: precursor pulse, purge, co-reactant pulse, purge.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/ald_method_comparison.jpg' | relative_url }}" alt="Comparison of PVD, CVD, ALD and AS-ALD">
  <figcaption>PVD / CVD / ALD / AS-ALD against thickness control, conformality, defects, patterning and throughput.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
ALD fixes both. Each half-cycle is a self-limiting surface reaction: the precursor covers the surface and then stops. Thickness is set by the number of cycles, and coverage is perfect on any shape the gas can reach.

What ALD does not fix is patterning. It deposits everywhere, so unwanted material has to be etched away afterwards, and on a complex 3D structure that etch is where edge-placement error appears. In the comparison it is the one row where ALD is still top-down.
</div>
</div>

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/ald_inhibitor_blocking.jpg' | relative_url }}" alt="Inhibitor blocking by SAM, SMI and polymer">
  <figcaption>An inhibitor (SAM, small-molecule, or polymer) pre-coats the region that must stay bare.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/ald_selectivity_cube.jpg' | relative_url }}" alt="Selectivity cube of precursor, inhibitor and substrate combinations">
  <figcaption>The combinatorial space: precursor × inhibitor × substrate. Only a thin band is selective.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
Area-selective ALD removes the etch step instead of improving it. An inhibitor is coated first on the regions that must stay bare, so the precursor can only stick where there is no inhibitor, and the pattern forms during the deposition itself.

This turns the problem into chemistry. Selectivity depends on the combination of substrate, inhibitor and precursor, and there are dozens of plausible combinations. Some work; others fail because the inhibitor lets the precursor through, breaks down, or the unwanted surface still grows. Testing each one in the lab costs exactly the time and money AS-ALD was meant to save.
</div>
</div>

## Approach

<div class="media-row">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/ald_theory_experiment.jpg' | relative_url }}" alt="Screening sequence from substrate-inhibitor test to experiment">
  <figcaption>The proposed order: four computational screens, then the chamber.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
The proposal is to run DFT calculations before the lab work: compute how strongly an inhibitor binds to each candidate surface, and send only the pairs that already show a clear difference to experiment.

The quantity that decides it is the adsorption energy:

$$E_{\text{ads}} = E_{\text{total}} - (E_{\text{surface}} + E_{\text{molecule}})$$

A large negative value means the molecule binds strongly; a positive value means it does not stick.

Slabs of hydroxylated Al₂O₃ and SiO₂ were built, acetylacetone was placed on each, and the structures were relaxed in VASP.
</div>
</div>

## Results & visualization

<div class="media-row media-wide">
<div class="media-col">
<div class="media-pair">
<figure>
  <img src="{{ '/assets/img/ald_al2o3_hacac.jpg' | relative_url }}" alt="Hacac adsorbed on a hydroxylated Al2O3 slab">
  <figcaption>Al₂O₃ : E<sub>ads</sub> = −2.3 eV</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/ald_sio2_hacac.jpg' | relative_url }}" alt="Hacac above a hydroxylated SiO2 slab">
  <figcaption>SiO₂ : E<sub>ads</sub> = +0.1 eV</figcaption>
</figure>
</div>
</div>
<div class="media-text" markdown="1">

| Surface              | E<sub>ads</sub> of Hacac | Meaning                                                  |
| -------------------- | ------------------------ | -------------------------------------------------------- |
| SiO₂ (hydroxylated)  | **+0.1 eV**              | inhibitor does not adsorb, precursor is free to deposit |
| Al₂O₃ (hydroxylated) | **−2.3 eV**              | inhibitor binds strongly, precursor is blocked          |

That is exactly the contrast area-selective ALD needs, and the reason is acid–base chemistry. Hacac is acidic because of its –OH group. The SiO₂ surface is also acidic and covered in –OH, so acid meets acid and they repel: the molecule stays away from the surface. Al₂O₃ has fewer surface –OH groups and acts as a Lewis base (an electron donor), so the acidic hydrogen of Hacac forms a strong hydrogen bond and the molecule locks onto the surface.
</div>
</div>

## Impacts

- Selectivity for this pair was found by calculation alone, without any experiment.
- The same two-slab calculation works for any substrate–inhibitor pair, so a long list of experiments becomes a short list.
- Shows DFT can work as a process-engineering tool: the screening saves chamber time.

## Skills

VASP · DFT · AVOGADRO · area-selective ALD process analysis


