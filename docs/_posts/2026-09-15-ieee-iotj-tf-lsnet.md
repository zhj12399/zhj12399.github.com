---
layout: post
title: "Paper Accepted by IEEE Internet of Things Journal"
date: 2026-09-15
display_date: "September 2026"
thumbnail: /pics/news/2026-09-iotj-tflsnet-thumb.jpg
excerpt: "A tiny neural network that turns an ordinary smartphone into a heart sound screening tool."
---

Our paper "**[TF-LSNet: Lightweight Heart Sound Classification via Large-Small Receptive Field Modeling and Reinforced Distillation](https://ieeexplore.ieee.org/document/11701489)**" has been accepted by **_IEEE Internet of Things Journal_**.<br>
Xin Ma\#, Enze Li\#, **Haojie Zhang**, Kun Qian, Bin Hu, and Björn W. Schuller.

<figure class="news-figure">
  <img src="{{ '/pics/news/2026-09-iotj-tflsnet-fig1.jpg' | relative_url }}" alt="System flowchart: smartphone microphone recording, the lightweight TF-LSNet model, conversion to an Android app, on-device classification, and application scenarios" width="1200" height="753" loading="lazy" decoding="async">
  <figcaption>Fig. 1. System flowchart for deploying the proposed TF-LSNet in the mobile heart sound analysis system.</figcaption>
</figure>

**What is phone auscultation?** The phone's built-in microphone records heart sounds, and a very small neural network classifies them on the device itself, with no server and no extra hardware. We designed two versions, a larger one for accuracy and a smaller one for very limited phones, and both are deployed in an Android app.
