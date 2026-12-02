---
layout: page
title: Learned Priors in Few-View X-ray Tomography of Integrated Circuits
description: A planted null-space test for how often a learned prior draws what the scan cannot see (independent project, proposed by Prof. George Barbastathis, MIT)
img:
importance: 2
category: research
---

This independent project was proposed by **Prof. George Barbastathis** (Department of Mechanical Engineering, Massachusetts Institute of Technology). It asks a simple question about learned reconstruction: when a scan has too few views to decide what is inside a chip, how often does the learned prior fill the gap with a structure that is not there?

**The test:**

- A planted null-space test: two wiring states with identical projections in a three-view scan sit beside a visible marker that is right in a fixed fraction of training circuits, so following a wrong marker draws a structure absent from the object
- A Hotelling-observer prediction of this hallucination rate, derived from the scan and the training circuits alone and recorded before training; across 39 synthetic conditions it matched a U-Net within 2.2 percentage points on average

**Implementation:**

- Pipeline in PyTorch and the ASTRA Toolbox: synthetic 2D/3D circuits (CircuitFaker rules), Poisson-noise projections at three to eleven views, and cross-sections from open X-ray laminography data of a real chip
- Runs on UW’s MedicineBow cluster with Slurm job arrays
- Compared SIRT, a U-Net, a PGAN re-implementation, and diffusion posterior samplers (DM4CT); on chip cross-sections a sampler that passed sharpness and data-consistency checks followed wrong markers in 59% of such zones, against 34% for a reference posterior sampler

**Status:** sole-author manuscript under review at _IEEE Transactions on Computational Imaging_: _How often does a learned prior draw what the scan cannot see? A planted null-space test for limited-angle X-ray tomography of integrated circuits_

**Tools:** PyTorch · ASTRA Toolbox · Slurm · UW ARCC MedicineBow
