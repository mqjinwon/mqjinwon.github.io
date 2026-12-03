---
title: "Decorate Face"
date: 2019-09-01
description: "Real-time face decoration application using OpenCV that overlays images and GIF animations on a video feed."
thumb: "/assets/img/projects/decorate-face.jpg"
links:
  paper: ""
  code: "https://github.com/mqjinwon/facedecorate"
  video: "https://www.youtube.com/watch?v=LuuNm3x00fA"
---

## Overview

A small SNOW-style app: it finds faces in a live video and draws stickers and animated GIFs on them.

## Method

OpenCV detects and tracks the face in each frame, and the app places the overlay at the tracked position. The UI is MFC.
