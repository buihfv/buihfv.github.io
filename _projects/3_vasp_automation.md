---
layout: page
title: Monitoring and Logging Tools for Multi-Server VASP Calculations
description: Bash tooling that shows who is using which GPU, blocks conflicting submissions, and reports every finished run to Sheets and Telegram.
img: assets/img/project_vasp_automation.jpg
importance: 3
category: work
related_publications: false
---

**July 2026 – September 2026**

## Overview

Built Bash tools for shared GPU servers: a monitor that shows who is using which GPU, launchers that check for free GPUs and CPU cores and flag conflicts before a VASP run starts, and an automatic log that reads each finished run (converged or not, energy, settings) and sends it to Google Sheets and Telegram. The tools run across three compute servers.

## Motivation

The group's calculations run on servers, one of them a shared external GPU server with no scheduler in front of it. That left two blind spots at opposite ends of a job's life.

Before submitting, there was no way to see whether the GPUs were already saturated or by whom. The usual tool, `nvidia-smi`, lists processes but not their owners, so there was no way to tell whose calculation was using a GPU. Members submitted into a full machine, everyone's jobs slowed down, and the cause was invisible.

After a run, the outcome sat in a directory nobody was watching. A job that had died at step three looked exactly like one still working, and a converged result months later carried no record of the settings that produced it.

## Approach

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/vasp_gpu_status.jpg' | relative_url }}" alt="resource_status output showing per-GPU load and per-user job allocation">
  <figcaption><code>resource_status</code>: per-GPU load and free memory, then every running calculation grouped by user and directory.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/vasp_cpu_status.jpg' | relative_url }}" alt="CPU availability section of the same report">
  <figcaption>The same report for CPUs: free cores and what is running on them.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**`resource_status`: showing who owns each job.** The script finds each GPU process's working directory, reads the owner from the path, and groups every job by user and calculation directory. The output lists each GPU's load and free memory (flagged OK or insufficient against a 15 GB threshold), then shows which GPUs each user's calculation is holding.

It also reports CPU usage and prints the safe way to stop a job: find the parent process and kill that, never a name match, which on a shared machine can kill other people's runs along with your own. (I killed everyone's calculations...It was my big mistake in 2026)
</div>
</div>

<div class="media-row">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/vasp_submit_check.jpg' | relative_url }}" alt="Submission commands for GPU and CPU VASP runs">
  <figcaption>One command per binary and device; rank count is reconciled with the devices actually assigned.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
**`gpu_submit` / `cpu_submit`: stopping a bad submission.** The launchers pick free GPUs automatically (or take an explicit list such as `-gpu 3 4`), match the number of processes to the GPUs actually assigned, and start the right VASP version (`vasp_std`, `vasp_gam` or `vasp_ncl`). A submission that would collide with a running job is flagged before it starts, not discovered afterwards.
</div>
</div>

**`vasp_notify.sh`: reading the result of a run.** After each run it checks whether the calculation converged, whether it ended normally, how long it took, how many ionic steps it finished, and the final largest force, along with the key input settings. The results go to a Google Sheets log, and a Telegram message sends an alert right away.

## Results & visualization

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/vasp_run_log.jpg' | relative_url }}" alt="Google Sheets log of finished VASP runs">
  <figcaption>Every finished run lands here: start and end time, path, convergence, energy and input settings.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
- Per-GPU load and per-user occupancy visible in one command, on a server that offers neither.
- Finished runs land in a Sheets log with convergence, energy, runtime and settings attached, and an alert arrives without anyone watching the terminal.
- The log is queryable after the fact, so a calculation can be traced back to the exact parameters that produced it.
</div>
</div>

## Impacts

- The launchers are in routine use by the group, not just by me. The monitoring gap they fill was a shared one.
- Failed runs surface in minutes instead of at the next login, which is the difference between re-queuing the same day and losing one.
- Every logged calculation keeps its own parameters, so a result stays reproducible after the working directory has been forgotten.

## Skills

Python · Bash · Linux · REST APIs (Google Script API, Telegram API) · multi-server workflow automation


