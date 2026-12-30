---
layout: post
title: Alert Assist
subtitle: Classifying Household Sound Alerts for People Who Are Hard of Hearing
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/alert_assist/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Brooks McQueen and Garrison Chan
---

Alert Assist classifies household auditory alerts and notifies the user with a blinking light that changes color based on the class of alert. An Arduino Nicla Vision uses its onboard microphone to recognize sounds from household appliances, doorbells, door knocking, and smoke or fire alarms. The team envisions a wearable that assists people who are hard of hearing, and notes that it is not intended for safety-critical situations. A 1D convolutional neural network, trained in Edge Impulse on clips drawn from AudioSet, FSD50K, ESC-50, and RealDESED and quantized to int8, classifies 1-second windows of audio in about 37 ms. The model reached 85.3% test accuracy; door knocks were classified best, while doorbells were most often missed as background noise.

<p align="center"> <img src="/assets/img/embed_ml/f26/alert_assist/block_diagram.png" alt="Alert Assist system block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/alert_assist/setup_2.jpg" alt="The Alert Assist prototype held in front of a microwave" width="45%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/alert_assist/alert_assist_project_summary.pdf)
