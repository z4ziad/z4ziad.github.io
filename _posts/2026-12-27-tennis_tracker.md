---
layout: post
title: Tennis Tracker
subtitle: Classifying Tennis Swings by Stroke and Spin from the Racket Handle
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/tennis_tracker/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Mohid Rattu and Miguel Salvacion
---

Tennis Tracker is a small motion sensor in a 3D-printed butt cap on a tennis racket that detects each swing and classifies it by stroke and spin: forehand, backhand, or overhead, and flat, topspin, or slice. An Arduino Nicla Sense ME and a LiPo battery sit in the snap-on cap, so nothing changes where the player holds the racket. The team collected their own data from three players, trained an 8-class time-series classifier in Edge Impulse (about 11K parameters, int8), and deployed it back to the board, which labels every swing live. Telling forehand from backhand was correct in every test, even for a player the model had not seen, but spin and overheads were much harder: full-label accuracy fell from 97% on the held-out test set to 65% on a new player.

<p align="center"> <img src="/assets/img/embed_ml/f26/tennis_tracker/block_diagram.png" alt="Tennis Tracker block diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/tennis_tracker/setup_1.jpg" alt="CAD render of the snap-on butt cap that holds the board and battery" width="60%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/tennis_tracker/tennis_tracker_project_summary.pdf)
