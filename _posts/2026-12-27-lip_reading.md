---
layout: post
title: Lip Reading
subtitle: Recognizing Words from Mouth Movements Without Audio
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/lip_reading/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Christopher Bernitsas and Jason Li
---

This project recognizes Hello, No, Stop, and Silence from camera input alone, without audio. A prototype built on the Arduino Nicla Vision captures a two-second clip, crops a fixed mouth region, and samples 16 grayscale frames; a lightweight CNN-based video classifier with 14,104 parameters then assigns the mouth movement to one of the four classes. The model was trained locally in TensorFlow on the team's own recordings, quantized to INT8 (about 19.7 kB), and deployed on the Nicla Vision's M7 core. In live testing it was correct on 29 of 40 attempts (72.5%): Hello (8 of 10) and Silence (9 of 10) were the most reliable, while No and Stop were each recognized 6 times out of 10.

<p align="center"> <img src="/assets/img/embed_ml/f26/lip_reading/block_diagram.png" alt="Lip Reading block diagram" width="80%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/lip_reading/setup_1.jpg" alt="The Lip Reading prototype screen showing the predicted word" width="80%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/lip_reading/lip_reading_project_summary.pdf)
