---
layout: post
title: Ronalduck
subtitle: Teaching an XGO-Duck Robot to Play Football with Camera Vision
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/ronalduck/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Milo Mendoza, Pranav Puranam, and Paphana Yiwsiw
---

Ronalduck is an XGO-Duck biped robot fitted with an Arducam IMX219 camera so that it can spot a ball and, eventually, kick it like a footballer. A FOMO object-detection model, trained in Edge Impulse on 223 self-collected ball images, finds the ball, while PPO policies trained in a simulator (Mujoco Lab) handle standing, walking, and kicking; both run on the Arduino UNO Q. The detector reached an F1 score of 0.78 and 72% test accuracy at 136 ms per inference. The duck walks, stays stable when pushed, and detects the ball on the camera feed, but the kick is not yet verified because the camera cable comes loose when the duck fully stretches its neck.

<p align="center"> <img src="/assets/img/embed_ml/f26/ronalduck/block_diagram.png" alt="Ronalduck block diagram" width="80%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/ronalduck/setup_2.jpg" alt="The Ronalduck robot on the bench" width="50%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/ronalduck/ronalduck_project_summary.pdf)
