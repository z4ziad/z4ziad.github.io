---
layout: post
title: ASL Letter Classifier
subtitle: Recognizing Sign Language Letters and Speaking Them Aloud on the Nicla Vision
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/asl_letter_classifier/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Jose Cestero, Mia Moto, and Andrew Liu
---

This project is an all-in-one American Sign Language (ASL) classifier for the Arduino Nicla Vision: the board captures an image through its camera, detects the signed letter with a classifier running on the device, and outputs audio for the detected letter. For this class, the system detects three letters (A, B, and C), with a fourth label for all other letters. A MobileNetV2 image classifier was trained on 96x96 images that the team collected with the Nicla's camera in front of a blank white background. On plain backgrounds, on-device accuracy was above 90% for A, B, and C while using under 250 kB of RAM and 500 kB of flash; accuracy dropped with moving backgrounds but stayed above 75%.

<p align="center"> <img src="/assets/img/embed_ml/f26/asl_letter_classifier/block_diagram.png" alt="ASL Letter Classifier block diagram" width="80%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/asl_letter_classifier/setup_1.jpg" alt="Camera view with the letter A classified at 98.4%" width="45%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/asl_letter_classifier/setup_2.jpg" alt="The Nicla Vision on its 3D-printed stand" width="40%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/asl_letter_classifier/asl_letter_classifier_project_summary.pdf)
