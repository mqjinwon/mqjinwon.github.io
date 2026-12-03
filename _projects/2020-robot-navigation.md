---
title: "Robot Navigation"
date: 2020-06-01
description: "Classical mobile-robot navigation from scratch: Voronoi roadmaps, A*, potential fields and Monte Carlo Localization."
thumb: "/assets/img/projects/robot-navigation.jpg"
links:
  paper: ""
  code: ""
  video: "https://www.youtube.com/watch?v=1EEiEgxuCQU"
---

## Overview

My own implementations of the classical navigation pipeline for a mobile robot.

## Method

A* searches a Voronoi roadmap for the global path. A potential field steers around obstacles on the way. The robot localizes with Monte Carlo Localization, a particle filter that uses an odometry motion model.
