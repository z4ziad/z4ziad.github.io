---
layout: post
title: Autonomous Robotics ii, Fall 2026
subtitle: Robot Learning Polocies
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/auto_robo/f26/lerobot_thumbnail.jpg
tags: [main_update]
comments: false
mathjax: true
author: Ziad Youssfi
---

# Yes, we spent a semester teaching robots to put a vial in a rack.  
Pick up a small vial. Put it in a rack. We could all do it while on the phone, half asleep, gulping coffee.      

Now teach a robot to do it without writing a single rule about how to move. That was the challenge this fall in Autonomous Robotics II, my course in ECE at Carnegie Mellon. Five student teams, three robot stations, and many vials to place in the rack.

<figure style="text-align: center;">
  <video width="100%" controls playsinline>
    <source src="/assets/video/auto_robo/f26/diffusion_all_output.mp4" type="video/mp4">
    Your browser doesn't support embedded video.
  </video>
  <figcaption><em>The diffusion model successfully inserting a vial into the rack.</em></figcaption>
</figure>

## Why not just program it?

Of course you can, and factories have done it for decades: move left, move down, close the gripper (i.e., inverse kinematics). It works beautifully until someone nudges the vial by two centimeters, or when there is no vial or rack. Then the robot confidently grabs a handful of air!

So we looked at three ways a robot can learn the job instead.

**Copying (Imitation learning).** A student moves one robot arm (the leader arm) by hand, and a second arm (the follower) mirrors it while the camera frames and arm servo joint angles are recorded. Do that a few dozen times, then train a transformer model on the recordings. The robot can then do the task itself. The catch is that it only knows what it has seen. One small slip puts it into La-La land, and things get creative.

**Learning from the web (Vision Language Action Models).** Start with a Vision Language model (VLM) that already knows what objects look like and what words mean, then connect it to the robot’s motors. Now the robot has a good idea what a vial is before it sees one. Sadly, reading the whole internet does not teach you how to pick a vial up. The web teaches *what*. Only robot practice teaches *how*.

**Learning from rewards (Reinforcement Learning).** Let the robot try, tell it when it got it right, and let it improve from its own attempts. This is how a robot could one day get better than the person who taught it. It also takes patience, because a real robot can’t practice at a thousand times normal speed, unless of course it is in a simulator.

## The big showdown (or just a friendly competition)

The teams recorded hundreds of demonstrations and pooled them into one shared dataset. Then they trained their robots and brought them to a final demo.

Each team warmed up with basic models, mostly ACT and Diffusion Policy. Then each one took on a different advanced model:

- **[DiT](https://huggingface.co/docs/lerobot/multi_task_dit) (Diffusion Transformer):** Diffusion Policy’s bigger sibling. It also reads written instructions, so one model can learn many tasks, and our team trained it on the class data.
- **[SmolVLA](https://huggingface.co/blog/smolvla):** Hugging Face’s compact model, small enough for an ordinary graphics card. It learned from robot recordings shared openly by the robotics community.
- **[π₀.₅](https://github.com/Physical-Intelligence/openpi):** Physical Intelligence’s upgrade of its π₀ model, built to cope better with places and objects it hasn’t seen before. Its action head uses a method called flow matching: it starts from random noise and refines it in a few steps into a whole burst of smooth motion.
- **[π₀-FAST](https://www.pi.website/research/fast):** the same family, with a different way of moving. It compresses motion a bit like a JPEG compresses a photo, then predicts it piece by piece, the way a chatbot predicts words.
- **[GR00T](https://github.com/NVIDIA/Isaac-GR00T):** NVIDIA’s open model, built with humanoid robots in mind. It learned from a mix of robot data, simulation, and videos of people. We asked it to handle one arm and a vial.

The rules were simple. One vial in the rack, one point. Extra points if the rack already had vials in it, because threading a vial in next to its neighbors is much harder. Many teams went straight for the hard version, which tells you something about our students.

Across 152 scored attempts, the robots succeeded 90 times, or 59%. Here is the part I enjoyed most:

| What the robot was running | Successes | Success rate |
| --- | --- | --- |
| Diffusion Policy plus learning from rewards (one team) | 9 of 10 | 90% |
| Diffusion Transformer, trained on our data (one team) | 8 of 10 | 80% |
| Diffusion Policy, a small model that learns by copying | 28 of 40 | 70% |
| ACT, another small copying model | 25 of 42 | 60% |
| Models pretrained on internet and robot data, then fine-tuned on ours (SmolVLA, π₀.₅, π₀-FAST, GR00T) | 20 of 50 | 40% |

The models we trained on our own demonstrations beat the famous pretrained ones. The best runs landed 9 out of 10.

My hunch is that sliding a vial into a tight slot is all about precision, and precision comes from practice on this exact robot, not from the internet. And although pretrained models are supposed to need fewer new data, on one narrow task like ours, plain imitation learning might still have the advantage.

One team went further and got a real robot learning from rewards, using a recent method called HIL-SERL. The robot practices, a person watches, and when things go wrong, the person takes over for a moment and shows it the way out. Think of a driving instructor with a second set of pedals. It landed 9 out of 10. The same team’s copying-only version also landed 9 out of 10, so we can’t call a winner yet. But getting a robot to learn from its own practice, on real hardware, within a one-semester course, is a win all by itself.

Before anyone cancels their giant AI model: this was a class demo, not a controlled study. Teams chose their own difficulty, and we had one task and a few weeks. Pretrained models should shine when the job keeps changing. But for one well-defined task, a model trained on good data for that task is hard to beat.

## The part that still amazes me

None of this required a giant lab. Kudos to the [LeRobot framework](https://huggingface.co/docs/lerobot/index) from Hugging Face for creating the SO-101 Robot, and to [NVIDIA's SO-101 workshop](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/index.html) for inspiring the setup. The arms are low-cost and partially 3D-printed. The software is open source. Each station ran on a desktop PC with a single consumer-grade graphics card. Not long ago, this kind of work belonged to big companies with fleets of robots and data centers. This fall, students did it in one semester in house.

So are manipulator robot arms about to take over science labs? At 59% success rate, your vials (and your lab technicians) are safe for now! But these robots learned the job from examples and practice, and the field is moving quickly.

**A huge thank you to my students,** who spent many hours patiently showing a robot arm the same thing over and over, and then cheering when it finally got it.

Want to look under the hood? The lectures and lab guides are on [GitHub](https://github.com/z4ziad/autonomous_robotics/tree/main/auto_robo_ii_f26).   
<figure style="text-align: center;">
  <video width="100%" controls playsinline>
    <source src="/assets/video/auto_robo/f26/diffusion_all_miss_2.mp4" type="video/mp4">
    Your browser doesn't support embedded video.
  </video>
  <figcaption><em>The diffusion model failing to insert a vial into the rack.</em></figcaption>
</figure>   

<figure style="text-align: center;">
  <video width="100%" controls playsinline>
    <source src="/assets/video/auto_robo/f26/diffusion_all_recovery.mp4" type="video/mp4">
    Your browser doesn't support embedded video.
  </video>
  <figcaption><em>The diffusion model autonomously recovering from a missed grab.</em></figcaption>
</figure>   

<figure align="center">
  <img src="/assets/img/auto_robo/f26/lerobot_lab_setup.jpg" alt="Our LeRobot lab setup" width="100%">
  <figcaption><em>Our LeRobot lab setup</em>.</figcaption>
</figure>



