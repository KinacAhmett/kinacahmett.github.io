---
layout: page
title: Hukuk Pusulası
description: Ask a consumer-law question in Turkish and get an answer with its legal source, without your data leaving your computer.
importance: 1
category: research
---

## Why

People describe private problems when they ask legal questions. Sending them to a cloud model means sharing that information. We wanted to know whether a model small enough for a home computer could do the job.

## How it works

1. You ask a question in plain Turkish.
2. The system finds the relevant articles of Turkish consumer law.
3. A local model writes an answer based on those articles.
4. The source appears with the answer, so you can check it yourself.

## What we found

We tested seven models on 200 questions; four are shown here. Faithfulness measures how well an answer sticks to the legal source.

| Model | Runs locally | Faithfulness |
|---|---|---|
| Qwen-3-8B | Yes | **0.605** |
| Gemini-3.1-Flash-Lite | No | 0.546 |
| Gemma-3-4B | Yes | 0.535 |
| DeepSeek-R1-7B | Yes | 0.247 |

A local model beat the cloud baseline, and one half its size came close. The reasoning-tuned model did worst.

## My part

I ran the full evaluation, co-designed how the law texts are split, and built the React interface and database. This was a team graduation project at TED University, supervised by Dr. Eren Ulu, and was published at IEEE IDAP'26.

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
  <a class="hukukpusulasi-button" href="https://github.com/KinacAhmett/HukukPusulasi-RAG">Code</a>
  <a class="hukukpusulasi-button" href="https://doi.org/10.1109/IDAP71869.2026.11727975">Paper</a>
</div>
