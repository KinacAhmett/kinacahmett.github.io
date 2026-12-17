---
layout: page
title: Drone Detection
description: Finding small, fast drones in RGB and thermal video, with 0.99 mAP on videos the model never saw.
importance: 2
category: research
---

## Why

Drones are small, fast and easy to lose against the background. Thermal video helps when a normal camera struggles. The goal was one detector that works on both.

## How it works

1. Start small: first experiments with YOLOv5 on a subset of the data.
2. Scale up: train YOLO11m on 299,056 RGB and thermal images.
3. Test fairly: measure on 32 videos the model never saw during training.

## What I found

| Metric | Validation |
|---|---|
| mAP@0.5 | **0.991** |
| Precision | 0.984 |
| Recall | 0.982 |
| F1 | 0.983 |

Measured on 61,444 images. All data comes from one public benchmark, so other cameras and drone types still need testing.

## My part

I trained and evaluated the detectors during my internship at BITES Defence & Aerospace in summer 2025. The project uses the public Anti-UAV benchmark, and its tracking code is adapted from the Anti-UAV project.

<style>
  .hukukpusulasi-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.5rem 1rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 0.375rem;
    color: var(--global-theme-color);
    text-decoration: none !important;
    transition: background-color 0.2s ease, color 0.2s ease;
  }

  .hukukpusulasi-button:hover,
  .hukukpusulasi-button:focus {
    background-color: var(--global-theme-color);
    color: var(--global-bg-color);
    text-decoration: none !important;
  }
</style>

<div style="display: flex; flex-wrap: wrap; gap: 0.5rem;">
  <a class="hukukpusulasi-button" href="https://github.com/KinacAhmett/DroneDetection">Code</a>
  <a class="hukukpusulasi-button" href="https://github.com/ZhaoJ9014/Anti-UAV">Anti-UAV benchmark</a>
</div>
