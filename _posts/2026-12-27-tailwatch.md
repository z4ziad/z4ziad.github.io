---
layout: post
title: TailWatch
subtitle: Rear Traffic Alerts for Cyclists
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/tailwatch/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Junseo Lee and Joonyoung Huh
---

TailWatch warns cyclists when a vehicle approaches from behind. A camera below the saddle watches the road, a fine-tuned YOLO26s detector locates and classifies vehicles, and the vehicle type and estimated distance set the warning level. The rider gets the warning through an LED strip on the stem (green, yellow, or red) and a vibration motor on each side of the handlebars, while a Raspberry Pi and Hailo accelerator ride in a bag strapped to the top tube. The detector was trained on 16,826 images across five classes (car, truck, bus, motorcycle, and bicycle) from the Vehicle Orientation Dataset and MIO-TCD, and scored 85.76% mAP@50 on the VOD validation set. On the road at Forbes and Murray, the LEDs stayed green when cars were far away and turned red as a car drew alongside the bike; low light was the main difficulty.

<p align="center"> <img src="/assets/img/embed_ml/f26/tailwatch/block_diagram.png" alt="TailWatch block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/tailwatch/setup_1.jpg" alt="A car passes the bike, with the rear camera view inset" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/tailwatch/setup_2.jpg" alt="LED strip on the stem and a vibration motor near each brake hood" width="80%"> </p>

[Watch the demo on YouTube.](https://youtu.be/agOhxgvyQAQ)  
[Get the complete PDF report.](/assets/img/embed_ml/f26/tailwatch/tailwatch_project_summary.pdf)
