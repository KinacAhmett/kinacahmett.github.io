---
title: HukukPusulası
description: Privacy-preserving legal QA for Turkish consumer law, running entirely on local hardware.
importance: 1
category: research
---

**Problem.** Sending legal questions to a cloud model can expose sensitive personal information.

**What we built.** A retrieval-augmented system that answers Turkish consumer-law questions from official legal sources, shows the source behind each answer, and runs on a single 8 GB GPU. Built as a team graduation project at TED University, supervised by Dr. Eren Ulu.

**My part.** I benchmarked six open models against a cloud baseline, co-designed the chunking strategy, and built the React interface and database.

**Result.** On 200 questions, a local 8B model (Qwen-3-8B) scored higher on faithfulness than Gemini-3.1-Flash-Lite (0.605 vs. 0.546). Published at IEEE IDAP'26.

**Links:** [Code](https://github.com/KinacAhmett/HukukPusulasi-RAG) · [Paper](https://doi.org/10.1109/IDAP71869.2026.11727975)
