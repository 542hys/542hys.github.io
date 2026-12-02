---
layout: academic-paper
title: "Reason First, Retrieve What Matters: Hypothesis-Guided Keyframe Selection for Long Video Understanding"
short_name: "HypoKFS"
collection: publications
category: manuscripts
permalink: /publication/2026-keyframe-selection
date: 2026-11-07
venue: "arXiv"
status: "Preprint"
first_author: true
home_order: 1
authors:
  - Yisong Hu
  - Junbo Wang
  - Yuke Li
  - Jiangbin Zheng
arxiv_url: https://arxiv.org/abs/2611.10609
paperurl: https://arxiv.org/pdf/2611.10609
figure:
  path: /images/publications/hypokfs.webp
  width: 1600
  height: 694
  alt: "HypoKFS uses a first pass over sparse frames to build answer hypotheses, then retrieves frames that best distinguish the remaining options."
  caption: "HypoKFS overview by Hu et al., Figure 2 of the arXiv preprint."
  source: https://arxiv.org/html/2611.10609v1#S3.F2
  license: https://creativecommons.org/licenses/by/4.0/
excerpt: "HypoKFS couples keyframe selection with evolving answer hypotheses, retrieving evidence that helps distinguish competing answers. The training-free framework improves Qwen3-VL accuracy on Video-MME from 69.1% to 72.9%."
---

## Abstract

HypoKFS starts with a sparse sample of frames and uses the model’s initial answer hypotheses to decide whether additional frames are needed. When the evidence is insufficient, the hypotheses guide retrieval toward frames that distinguish between competing answers. The model then updates its answer using the new evidence and can repeat the process.

The training-free framework improves Qwen3-VL accuracy on Video-MME from 69.1% to 72.9%. The study also evaluates HypoKFS on LongVideoBench and MLVU.
