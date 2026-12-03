---
title: "Linetracer"
date: 2018-06-01
description: "Autonomous line-following robot using ATmega128, IR sensors, and PD control."
thumb: "/assets/img/projects/linetracer.jpg"
links:
  paper: ""
  code: ""
  video: "https://www.youtube.com/watch?v=H1ffnLGRvIE"
---

## Overview

An embedded line-following robot built on an ATmega128.

## Method

An 8-channel IR array reads the line, and the ADC values are normalized after a calibration run. A PD controller (Kp = 0.43, Kd = 0.4) turns the line offset into differential PWM for the two motors.
