---
layout: post
title: "Paper Accepted by IEEE Transactions on Instrumentation and Measurement"
date: 2025-09-20
thumbnail: /pics/news/2025-09-tim-bioradar-thumb.jpg
excerpt: "Listening to the heartbeat with radar: contactless ECG reconstruction with a tiny model that runs on a microcontroller."
---

Our paper "**An Onboard Executable Multitask Network Model for Bioradar-Based ECG Signal Reconstruction Using High-Fidelity DHD Signals**" has been accepted by **_IEEE Transactions on Instrumentation and Measurement_**.<br>
Fuze Tian\#, **Haojie Zhang**\#, Jie Liu, Jingyu Liu, Mingqi Zhao, Kun Qian, Qinglin Zhao, Bin Hu, Yoshiharu Yamamoto, and Björn W. Schuller.

<figure class="news-figure">
  <img src="{{ '/pics/news/2025-09-tim-bioradar-fig1.jpg' | relative_url }}" alt="Overview of the bioradar system: thoracic vibrations, I/Q baseband signal acquisition, arctangent demodulation, the lightweight U-Net ECG reconstruction model and deployment on a microcontroller" width="1400" height="598" loading="lazy" decoding="async">
  <figcaption>Fig. 1. An overview of the designed high-SNR I/Q baseband signal acquisition bioradar system, the developed high-linearity arctangent demodulation method, and the proposed lightweight U-Net-based model for high-fidelity ECG signal reconstruction.</figcaption>
</figure>

**Radar “auscultation”.** Our bioradar listens to the heartbeat without touching the body: it senses the tiny vibrations of the chest wall, and a lightweight U-Net turns them into an ECG waveform. The model reaches a Pearson correlation of up to 95.17% with the reference ECG, and it is small enough to run on a microcontroller, using only about 29 MB of RAM and 380 mW.
