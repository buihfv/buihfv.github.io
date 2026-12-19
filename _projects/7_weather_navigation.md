---
layout: page
title: Weather-Aware Navigation Using Estimated Arrival Times
description: A C navigation tool that shows the forecast for each point on a route at the time you will actually be there.
img: assets/img/project_weather_nav.jpg
importance: 7
category: work
related_publications: false
---

**August 2025 – December 2025** · C Programming Basic

## Overview

Built a navigation tool in C that estimates when a driver will reach each point on a route and shows the weather forecast for that point at that time, instead of one snapshot at departure. It combines navigation, map and Korea Meteorological Administration (KMA) forecast APIs, matches estimated arrival times to hourly forecasts, and marks the weather every 5 km along the route on an interactive map.

## Motivation

<div class="media-row">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/nav_motorcycle.jpg' | relative_url }}" alt="Motorcycle at night">
  <figcaption>On two wheels the question stops being academic.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
Navigation apps show the forecast only where you are now or where you are going, as a single snapshot taken at departure.

On a long drive, what matters is different: the rain you will meet at the mountain pass two hours from now. That depends on position and time together, and no consumer app combines the two.

The gap is sharpest for anyone whose vehicle has no roof, which is where the idea came from.
</div>
</div>

## Approach

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/nav_architecture.jpg' | relative_url }}" alt="Three data sources combined by a C program into a browser map">
  <figcaption>Three public feeds (KMA forecasts, Kakao Navi, Kakao Maps) joined in C and emitted as a browser map.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/nav_dataflow.jpg' | relative_url }}" alt="Module-level data flow between main.c and the API headers">
  <figcaption>Module-level flow: <code>main.c</code> → geocoding → routing → forecast → HTML.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
```
main.c            →  Kakao_local.h   →  Kakao_mobility.h  →  Kma_ultra.h   →  HTML map
origin / destination  address → coords    route geometry      per-point,      interactive
input                                     and travel time     per-time forecast   output
```

- **Geocoding.** `Kakao_local.h` turns the typed start and destination into coordinates.
- **Route.** `Kakao_mobility.h` returns the route shape and total travel time.
- **Arrival time.** The travel time is spread along the route in proportion to distance, so any point gets an estimated arrival time. If 10 km takes 100 minutes, the 3 km mark is reached after about 30 minutes.
- **Sampling.** The raw route has far more points than the forecast grid can use, so it is simplified and sampled every 5 km: enough to catch a weather front, few enough to stay within API limits.
</div>
</div>

<div class="media-row">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/nav_grid_map.jpg' | relative_url }}" alt="KMA nationwide forecast grid">
  <figcaption>KMA publishes on its own map grid, not in latitude and longitude.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
- **Coordinate conversion.** Forecasts are organised by grid cell, not by latitude and longitude, so each sample point is converted to KMA's grid before querying.
- **Forecast matching.** `Kma_ultra.h` gets the hourly forecast for each grid cell and picks the hour that matches the point's estimated arrival time, not the departure time.
- **Output.** The result is written as an interactive HTML map with the forecast attached to each waypoint.
</div>
</div>

## Results & visualization

<div class="media-row media-wide">
<div class="media-col">
<figure>
  <img src="{{ '/assets/img/nav_route_output.jpg' | relative_url }}" alt="Generated route map with per-waypoint forecast labels">
  <figcaption>Generated output: the route sampled every 5 km, each marker carrying the forecast for its own arrival time.</figcaption>
</figure>
<figure>
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/nav_demo_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/nav_demo.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video.
  </video>
  <figcaption>End-to-end run: two place names typed in, map generated and opened in the browser.</figcaption>
</figure>
</div>
<div class="media-text" markdown="1">
- A working end-to-end tool: type two place names and get a map where every 5 km shows the forecast for the moment you arrive.
- Two unrelated public APIs combined by both place and time, written in C without helper libraries for the joining.
- The output is a plain HTML file that opens in any browser.
</div>
</div>

## Impacts

- The project is really a data-integration problem. Collecting, parsing and reconciling two raw external data sources with different coordinate systems and time steps is the part that carries over to research work.
- Writing it in C, without a data-frame library, made the parsing and memory handling explicit.

## Skills

C · REST APIs (Kakao Local, Kakao Mobility, KMA forecast) · JSON parsing · WGS84 → KMA grid coordinate conversion · linear interpolation · HTML map generation
