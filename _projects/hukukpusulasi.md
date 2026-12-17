---
layout: page
title: HukukPusulası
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

We tested seven models on 200 questions. Faithfulness measures how well an answer sticks to the legal source. Four of them are shown here.

| Model | Runs locally | Faithfulness |
|---|---|---|
| Qwen-3-8B | Yes | **0.605** |
| Gemini-3.1-Flash-Lite | No | 0.546 |
| Gemma-3-4B | Yes | 0.535 |
| DeepSeek-R1-7B | Yes | 0.247 |

A local model beat the cloud baseline, and one half its size came close. The reasoning-tuned model did worst.

## My part

I ran the full evaluation, co-designed how the law texts are split, and built the React interface and database. This was a team graduation project at TED University, supervised by Dr. Eren Ulu, and was published at IEEE IDAP'26.

<div class="flex flex-wrap gap-3">
  <a class="inline-flex items-center rounded-md bg-blue-600 px-4 py-2 font-semibold text-white no-underline hover:bg-blue-700" href="https://github.com/KinacAhmett/HukukPusulasi-RAG">Code</a>
  <a class="inline-flex items-center rounded-md border border-gray-300 px-4 py-2 font-semibold no-underline hover:bg-gray-100" href="https://doi.org/10.1109/IDAP71869.2026.11727975">Paper</a>
</div>
