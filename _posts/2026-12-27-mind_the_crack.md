---
layout: post
title: Mind the Crack
subtitle: Real-Time Sidewalk Crack Detection on the Arduino Nicla Vision
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/mind_the_crack/crack_frame.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Harmony Lau and Evis Yu
---

Mind the Crack is a low-resource embedded ML system that detects sidewalk cracks in real time on an Arduino Nicla Vision. Mounted on a trolley that stands in for a sidewalk robot, the board classifies each camera frame on the device and notes a crack's location, and a dashboard maps every detected crack for review and maintenance reporting. The team collected 3,104 frames around campus, labeled them as crack, hairline crack, or no crack, and trained a MobileNetV2 0.35 image classifier in Edge Impulse with transfer learning on 96x96 grayscale input. On held-out test recordings the accuracy was 93.8%, and the int8 model runs in 86 ms per frame, fast enough for the 10 Hz camera. It did miss some cracks, with a recall of 82% for crack and 73% for hairline crack.

<p align="center"> <img src="/assets/img/embed_ml/f26/mind_the_crack/model_architecture.png" alt="Mind the Crack model architecture" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/mind_the_crack/sample_frames.png" alt="Sample frames labeled no crack, hairline, and crack" width="80%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/mind_the_crack/dashboard.jpg" alt="Mind the Crack dashboard showing a map of detected cracks" width="90%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/mind_the_crack/mind_the_crack_project_summary.pdf)
