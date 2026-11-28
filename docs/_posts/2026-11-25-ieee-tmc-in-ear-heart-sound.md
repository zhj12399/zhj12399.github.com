---
layout: post
title: "Paper Accepted by IEEE Transactions on Mobile Computing"
date: 2026-11-25
thumbnail: /pics/news/2026-11-tmc-in-ear-thumb.jpg
excerpt: "Turning ordinary earbuds into a stethoscope: our in-ear heart sound system for mobile cardiovascular screening."
---

Our paper "**Sound from Ear to Heart: Introducing an In-Ear Acquisition and AI-Based System for Mobile Cardiovascular Health Monitoring**" has been accepted by **_IEEE Transactions on Mobile Computing_**. Authors: Enze Li, **Haojie Zhang**, Xin Ma, Kun Qian, Fuze Tian, Bin Hu, Yoshiharu Yamamoto, and Björn W. Schuller.

<figure class="news-figure">
  <img src="{{ '/pics/news/2026-11-tmc-in-ear-fig1.jpg' | relative_url }}" alt="Overview of the in-ear heart sound framework: ear anatomy and acquisition principle, the recording setup, and the mobile recovery and screening workflow" width="1800" height="959" loading="lazy" decoding="async">
  <figcaption>Fig. 1. Overview of the proposed framework. (a) Ear anatomy, vascular transmission pathway, and in-ear acquisition principle. (b) Custom setup for synchronised bilateral in-ear and reference electronic-stethoscope recording. (c) Workflow of the mobile-assisted in-ear heart sound recovery and screening system.</figcaption>
</figure>

**What is an in-ear stethoscope?** Wear earbuds in a quiet room and you can sometimes feel your own heartbeat. Heart vibrations travel through the body by bone conduction and are amplified inside the sealed ear canal (the *occlusion effect*). We turn this effect into a sensing method: an ordinary in-ear earphone records heart sounds directly from the ear, with no chest-worn stethoscope and no need to find the right spot on the chest.

* **Recording.** A shared-clock setup captures the left ear, the right ear and a reference electronic stethoscope at the same time, so the in-ear signal can be learned against a sample-aligned reference.
* **Recovery.** A Dual-Channel UNet (DCUNet) cleans up and reconstructs the weak, noisy in-ear signal. Its lightweight version reaches a Pearson correlation of 85.67% with the reference stethoscope.
* **Screening.** A physics-inspired contrastive network (PiCNet) detects abnormal heart sounds. Its lightweight version reaches 92.5% UAR on PhysioNet/CinC 2016 with only 1.09M parameters.
* **On your phone.** Both models run on a smartphone.

This is a screening-oriented proof of concept for quiet or playback-free situations such as short resting measurements, spot checks and sleep, not a replacement for clinical diagnosis.
