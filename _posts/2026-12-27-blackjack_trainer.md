---
layout: post
title: Blackjack Trainer
subtitle: Reading Cards and Showing the Basic-Strategy Move on the Nicla Vision
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/embed_ml/f26/blackjack_trainer/setup_1.jpg
tags: [projects_fall_26]
comments: false
mathjax: true
author: Yagneek Patlola and Om Anavekar
---

This tabletop blackjack trainer identifies a blackjack hand and shows the basic-strategy move, with all inference on the device. An Arduino Nicla Vision on a boom arm looks straight down at the cards: classical edge detection finds and straightens each card, a small int8 CNN reads the rank from 32x32 grayscale corner crops, and the result is voted over recent frames. The move, along with dealer-hits and win/lose/push results, goes over Bluetooth to a laptop display. The model was pretrained on the public Roboflow Playing Cards set and fine-tuned on about 265 frames of two decks captured on the Nicla. The deployed model read every held-out card from both decks in about 7 ms with a 36 KB model, though the report cautions that this overstates accuracy on a brand-new deck.

<p align="center"> <img src="/assets/img/embed_ml/f26/blackjack_trainer/block_diagram.png" alt="Blackjack Trainer system diagram" width="90%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/blackjack_trainer/setup_1.jpg" alt="Nicla Vision on a boom arm pointing down at face-up cards" width="80%"> </p>

<p align="center"> <img src="/assets/img/embed_ml/f26/blackjack_trainer/setup_2.jpg" alt="What the Nicla sees, with card outlines, ranks, and confidence" width="70%"> </p>

[Get the complete PDF report.](/assets/img/embed_ml/f26/blackjack_trainer/blackjack_trainer_project_summary.pdf)
