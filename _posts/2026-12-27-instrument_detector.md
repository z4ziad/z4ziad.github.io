---
layout: post
title: Music Instrument Detector
subtitle: Hearing Which Instruments Are Playing on the Arduino Nicla Vision
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/instrument_detector/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Leen Altwayan, Sarah Alharbi, and Segun Ogunwemimo
---

This instrument detector runs entirely on an Arduino Nicla Vision. Every half second, the board listens to the last second of sound through its microphone and decides which instruments are playing: drum kit, guitar, piano, and vocals, plus background noise, with several possible at once. The team designed and trained their own multi-label CNN in Keras (about 187,000 parameters, 195 KB as int8) using OpenMIC-2018, a hand-checked version of it, and MoisesDB, then deployed it with Edge Impulse's Bring Your Own Model feature. A browser dashboard shows the results live as a band on stage. Drum kit worked best (per-song F1 of 0.89 on the hand-checked test clips), while piano was the hardest: live, it often disappears when other instruments start.

<p align="center"> <img src="/assets/img/embed_ml/f26/instrument_detector/block_diagram.png" alt="Music Instrument Detector block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/instrument_detector/setup_1.jpg" alt="The team with the live band-on-stage dashboard" width="80%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/instrument_detector/instrument_detector_project_summary.pdf)
