---
layout: post
title: EMG Cursor
subtitle: Controlling a Computer with Wrist Motion and Forearm Muscle Gestures
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/emg_cursor/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Bing Bhakdibhumi, Tatyana Cruz, and Jamari Toussaint
---

EMG Cursor is an accessibility application that lets users operate their computer using only their hand. A motion sensor on the wrist moves the mouse cursor, and flexing the forearm muscles into different gestures triggers configurable accessibility actions on both Mac and Windows. In the final build, an Arduino Nano runs a 1D CNN that classifies EMG gestures from data the team collected themselves (400 two-second samples), a Nicla Vision's IMU tracks the cursor, and a Python script on the laptop turns both into mouse actions. The EMG model reached 97.7% validation accuracy at about 1 ms per inference and worked very well in live testing, while a second model for IMU gestures, trained on a public dataset, was hard to use reliably live and was cut from the system.

<p align="center"> <img src="/assets/img/embed_ml/f26/emg_cursor/block_diagram.png" alt="EMG Cursor block diagram" width="70%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/emg_cursor/setup_1.jpg" alt="EMG sensors on the forearm and the wrist-mounted motion sensor next to the laptop" width="80%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/emg_cursor/emg_cursor_project_summary.pdf)
