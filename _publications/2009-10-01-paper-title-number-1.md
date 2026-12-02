---
layout: academic-paper
title: "Boundary2Chapter: Efficient Long-Form Video Chaptering via Boundary-Centric Temporal Modeling"
collection: publications
category: conferences
permalink: /publication/2025-acmmm-boundary-detection
date: 2026-01-01
venue: "AAAI 2027"
status: "Accepted"
first_author: true
home_order: 2
figure:
  path: /images/publications/boundary2chapter.webp?v=framework
  width: 1588
  height: 798
  alt: "Boundary2Chapter pipeline. The chapter planner calls BoundaryScout to select chapter boundaries and VisionProbe to caption frames where speech is insufficient. ChapterComposer combines the resulting evidence to generate timestamped chapters."
  caption: "Boundary2Chapter framework with Chapter Planner, BoundaryScout, VisionProbe, and ChapterComposer."
excerpt: "Boundary2Chapter models chapter boundaries from scene, speech, and visual cues and retrieves targeted visual descriptions when needed. On VidChapters-7M, it improves chaptering quality and reduces post-ASR inference time by 53.9%."
---

## Summary

Boundary2Chapter uses BoundaryScout to predict chapter boundaries from scene transitions, speech changes, and visual semantics. ChapterPlanner calls VisionProbe for targeted visual descriptions when the available context is insufficient. The LoRA-tuned ChapterComposer then uses the predicted boundaries, time-aligned speech, and optional visual evidence to generate chapters. On VidChapters-7M, the framework improves chaptering quality and reduces post-ASR inference time by 53.9%.
