---
layout: post
title: Embedded ML, Fall 2026
subtitle: Continuous Improvements and Changes
#gh-repo: daattali/beautiful-jekyll
#gh-badge: [star, fork, follow]
thumbnail-img: /assets/img/counting_mms.png
tags: [main_update]
comments: false
mathjax: true
author: Ziad Youssfi
---

In this Fall 2026 offering of the Embedded ML course, I implemented the following changes:   
* I continued to expand course enrollment.   
* I switched the assignment microcontroller from the Adruino Nano 33 BLE to the Arduino Pro Nicla Vision, which offers more memory and computing power. The Nicla Vision’s larger memory and dual cores enabled more challenging implementations, with the ML model running on the M7 core and the tight timing control loop on the M4 core, using RPC synchronization between the two cores. Moreover, the Nicla Vision enabled a more challenging object-detection assignment in which I asked students to count the number of M&M candies by color (see image below).   
* I allowed the students to use agentic AI for project development as long as they cited it. The rationale is that students still need to collect and clean their own data, develop ML models, deploy them, and physically test their accuracy on the hardware. Thus, project complexity remained the same as in previous iterations of the course, but project packaging, UI, and glue code improved.

### Projects Highlights:
Overall, students responded positively to the changes, and as always, I loved the energy and excitement they brought to their projects. To highlight just a couple of projects among many excellent ones:  

* [**TailWatch,**](/2026-12-27-tailwatch/) where students cropped images around the horizon before feeding them to an object detection model to detect cars farther out to alert bicyclists. The project was inspired by the [Copilot device, made by Velo](http://velo.ai) that is being developed in Pittsburgh.  
* [**Music Instrument Detector,**](/2026-12-27-instrument_detector) where students built their own multi-label audio classification model to classify multiple music instruments simultaneously.
 
[**Please check out the student projects for Fall 2026!**](/mbed_dl/projects_f26)

<figure align="center">
  <img src="/assets/img/counting_mms.png" alt="Counting M&Ms" width="100%">
  <figcaption>Student assignement to count M&M candy by color using object detection on the Nicla Vision.</figcaption>
</figure>
<figure align="center">
  <img src="/assets/img/ABX00051_01.iso_1000x750.jpg" alt="Counting M&Ms" width="30%">
  <figcaption>The Nicla Vision.</figcaption>
</figure>