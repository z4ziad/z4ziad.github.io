---
layout: post
title: Duck Duck Go
subtitle: Voice Control for a 3D-Printed Biped Duck Robot
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/duck_duck_go/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Caitlyn Fong, Nicolas Keck, and T'sairus Beasley
---

Duck Duck Go is an open-source, 3D-printed biped robot, based on Pollen Robotics' Microduck, that already walks using its bundled reinforcement-learning policies. The team's contribution is on-device voice control: a keyword-spotting model listens through a USB microphone for spoken commands (go, stop, left, right, forward, backward, happy, and wow) and maps each recognized word to one of the duck's walking or behavior commands. The model is a MobileNetV2 trained in Edge Impulse on Google Speech Commands v2 clips, quantized to int8, and run on the Arduino UNO Q. It reached 90.6% held-out test accuracy across 10 classes and recognized 9 of 10 words in a live test, though it occasionally missed commands when background chatter was present during the demo.

<p align="center"> <img src="/assets/img/embed_ml/f26/duck_duck_go/block_diagram.png" alt="Duck Duck Go block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/duck_duck_go/setup_1.jpg" alt="The Duck Duck Go robot" width="40%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/duck_duck_go/duck_duck_go_project_summary.pdf)
