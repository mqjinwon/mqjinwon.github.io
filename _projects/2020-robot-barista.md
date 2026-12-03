---
title: "Robot Barista"
date: 2020-03-01
description: "4-DoF manipulator for automated drip coffee preparation using YOLO-v3 for target detection."
thumb: "/assets/img/projects/robot-barista.jpg"
links:
  paper: ""
  code: ""
  video: "https://www.youtube.com/watch?v=i4ujhJYKSMM"
---

## Overview

A 4-DoF arm that pours water for drip coffee.

## Method

YOLO-v3 finds the cup and gives its position. A Cortex-M4 board drives the stepper motors that pour water into the dripper.
