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
  path: /images/publications/vsga.webp
  width: 960
  height: 432
  alt: "Video frames branch into boundary evidence and content evidence, which jointly support chapter boundary and title prediction."
  caption: "Method schematic showing the two visual evidence streams used in chapter prediction."
excerpt: "VSGA selects visual evidence for chapter boundaries and chapter content separately. It combines a boundary-supervised LoRA selector with cross-modal complementarity modeling to improve boundary and title prediction under a sparse visual budget."
---

## Summary

VSGA separates the visual evidence needed to locate chapter boundaries from the evidence needed to describe chapter content. A boundary-supervised LoRA selector and cross-modal complementarity modeling work together to improve boundary and title prediction from a small set of frames.
