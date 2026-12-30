---
layout: post
title: Fingertip Force Maps
subtitle: Contact, Force and Force Maps Computed on the Fingertip
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/fingertip_force_maps/block_diagram.png
tags: [projects_fall_26]
comments: false
mathjax: true
author: Zheng Liu
---

Robotic hands still struggle to tell whether a held object is secure, slipping, or being crushed, and a fingertip that only streams raw magnetic-field readings leaves that judgment to the robot's main computer. This project moves the computation onto the fingertip itself. A convolutional neural network on the fingertip's Teensy 4.0 reads 16 three-axis Hall sensors under a magnet-array skin and reports contact, normal force, the contact centroid, and a 16 x 16 force map. The board runs the sensor scan, a rule-based noise filter, and the int8 network at 155 Hz, producing maps at 51.6 Hz. In the final demonstration it ran for 128.6 minutes without missing a frame deadline and registered 202 of 203 presses as contact. Force and position accuracy fell short of the proposal's targets, which the report attributes to the skin and the training data rather than to model size.

<p align="center"> <img src="/assets/img/embed_ml/f26/fingertip_force_maps/block_diagram.png" alt="Training path and on-board runtime path of the fingertip force-map system" width="90%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/fingertip_force_maps/fingertip_force_maps_project_summary.pdf)
