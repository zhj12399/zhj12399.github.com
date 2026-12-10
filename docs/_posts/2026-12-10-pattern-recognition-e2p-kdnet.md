---
layout: post
title: "Paper Accepted by Pattern Recognition"
date: 2026-12-10
display_date: "December 2026"
thumbnail: /pics/news/2026-12-pr-e2pkdnet-thumb.jpg
excerpt: "Learning from ECG during training, screening with heart sound only."
---

Our paper "**E2P-KDNet: ECG-to-PCG Privileged Knowledge Distillation Network for PCG-only Cardiac Screening**" has been accepted by **_Pattern Recognition_**.<br>
Enze Li, Xin Ma, Yifan Feng, Yang Tan, **Haojie Zhang**, Kun Qian, Bin Hu, and Björn W. Schuller.

<figure class="news-figure news-figure-medium">
  <img src="{{ '/pics/news/2026-12-pr-e2pkdnet-fig1.jpg' | relative_url }}" alt="Overview of E2P-KDNet: paired ECG and heart sound recordings guide a teacher during development, while the deployed student needs only the heart sound" width="1000" height="800" loading="lazy" decoding="async">
  <figcaption>Fig. 1. Paired ECG and PCG are available during development, whereas deployment uses PCG only. ECG-aware teachers provide privileged supervision for PCG-based abnormal heart-sound and heart failure with reduced ejection fraction (HFrEF) screening.</figcaption>
</figure>

**Learning from ECG, screening with sound only.** In low-cost stethoscope screening an ECG is often not available. Our model learns from paired ECG and heart sound recordings during training, but at screening time it needs only the heart sound, so a digital stethoscope is enough.
