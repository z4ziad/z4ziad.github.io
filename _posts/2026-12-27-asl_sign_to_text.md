---
layout: post
title: ASL Sign to Text
subtitle: Real-Time American Sign Language Word Recognition on a Raspberry Pi 5
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/asl_sign_to_text/setup_2.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Zhanhao Ruan, Yuyang Wu, and Lishan Shi
---

This project watches a person sign a word in American Sign Language (ASL) and shows the word as text on a screen in real time. It recognizes seven everyday signs (hello, thank you, yes, no, bye, please, and father), and everything runs on a Raspberry Pi 5 with its camera, so no video leaves the device. MediaPipe hand and body points feed a small 1D convolutional network (about 25,000 parameters, 35.7 KB in INT8) trained on Google's ASL Signs dataset from Kaggle. Live on the Pi, the final model recognized 32 of 35 prompts (91%), and it scored 88.5% on 400 test clips from signers it had never seen; father was the weakest sign, at 2 of 5.

<p align="center"> <img src="/assets/img/embed_ml/f26/asl_sign_to_text/block_diagram.png" alt="ASL Sign to Text block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/asl_sign_to_text/setup_1.jpg" alt="Demo setup with the monitor showing the recognized word" width="40%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/asl_sign_to_text/setup_2.jpg" alt="The Pi's screen during a live test" width="70%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/asl_sign_to_text/asl_sign_to_text_project_summary.pdf)
