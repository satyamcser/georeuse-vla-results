# GeoReuse-VLA: geometry-addressed KV-cache reuse for vision-language-action inference

**Satyam Mishra** · Instructor (Lecturer): **Prof. Dr. Sehoon Kim (김세훈)**
Course: AI.70300 Systems and Applications of Artificial Intelligence and Machine Learning, Fall 2026, **KAIST**

**Project page: https://satyamcser.github.io/georeuse-vla-results/**

> Geometry detects stale cache reuse precisely, but on LIBERO-Spatial stale reuse never cost success and there were only milliseconds to save, so geometry-aware reuse did not pay off.

- [Technical report (PDF)](assets/pdf/GeoReuse_VLA_Report.pdf)
- [Slides (PDF)](assets/pdf/GeoReuse_VLA_Deck.pdf)
- Video demos: [`assets/video/`](assets/video/)

![GeoReuse pipeline](assets/img/fig_architecture.png)

## Results at a glance (OpenVLA-OFT 7B + VLA-Cache, LIBERO-Spatial)

| Value | Meaning |
| :---: | --- |
| **62–100%** | of VLA-Cache's reused head-camera tokens are geometry-unsafe after a 3 cm to 20 cm camera shift (0% without a shift) |
| **+12.6 ms** | GeoReuse vs VLA-Cache per query, live (loaded host) |
| **−3.3 ms** | VLA-Cache vs full inference: all the room there was |
| **72/72** | distinct episodes succeeded, every arm, up to 20 cm and 10° yaw |

Caveat: seeds 7/11/13 replay byte-identical rollouts, so each arm and condition has 4 distinct episodes. Live timings are engineering runs on a loaded host, not certification.

![Camera-shift sweep](assets/img/fig_sweep.png)

## About this repository

This repository holds only the static project page (`index.html`) and its assets (figures, PDFs, videos), served with GitHub Pages.
