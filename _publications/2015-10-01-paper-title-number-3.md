---
layout: academic-paper
title: "VSGA: Dual-Evidence Visual Acquisition for LLM-Based Long-Form Video Chaptering"
collection: publications
category: manuscripts
permalink: /publication/2026-tmm-vsga
date: 2026-01-01
venue: "IEEE Transactions on Multimedia (TMM)"
status: "Under review, 2026"
first_author: true
home_order: 3
figure:
  path: /images/publications/vsga.webp?v=framework
  width: 994
  height: 410
  alt: "VSGA acquires boundary evidence and complementary visual frames, fuses them into captions, and combines the captions with the transcript to prompt a language model to generate timestamped chapters."
  caption: "VSGA framework showing boundary evidence acquisition, complementary visual acquisition, and evidence fusion."
excerpt: "VSGA selects visual evidence for chapter boundaries and chapter content separately. It combines a boundary-supervised LoRA selector with cross-modal complementarity modeling to improve boundary and title prediction under a sparse visual budget."
---

## Summary

VSGA separates the visual evidence needed to locate chapter boundaries from the evidence needed to describe chapter content. A boundary-supervised LoRA selector and cross-modal complementarity modeling work together to improve boundary and title prediction from a small set of frames.
