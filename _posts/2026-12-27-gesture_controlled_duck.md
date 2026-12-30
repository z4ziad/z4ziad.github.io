---
layout: post
title: XGO-Duck Gesture-Controlled Robot
subtitle: Driving a Walking Duck Robot with Hand Gestures
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/gesture_controlled_duck/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Patricia Huang, Hanlei Wu, and Yi Xu
---

This project lets users control an XGO-Duck robot with hand gestures. A Nicla Vision camera recognizes each gesture on the board, and the robot walks forward or backward, turns, stops, or grabs an object in response. The team 3D-printed the robot's structural parts and installed and wired its servos and control board themselves. The gesture classifier is a MobileNetV2 fine-tuned in Edge Impulse on 2,659 images from 11 people across seven classes (up, down, left, right, grab, stop, and other), and an Arduino UNO Q runs a pretrained gait model that turns velocity commands into joint targets. The INT8 model classified 88.99% of the test images correctly; left and down were the most reliable gestures, and the catch-all other class was the weakest at 71.8% recall.

<p align="center"> <img src="/assets/img/embed_ml/f26/gesture_controlled_duck/block_diagram.png" alt="XGO-Duck Gesture-Controlled Robot block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/gesture_controlled_duck/setup_1.jpg" alt="The assembled XGO-Duck holding a tissue in its beak" width="35%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/gesture_controlled_duck/gesture_controlled_duck_project_summary.pdf)
