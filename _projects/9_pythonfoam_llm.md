---
layout: page
title: In-situ LLM Interpretation of Running CFD Simulations
description: A local multimodal language model that reads a running OpenFOAM simulation through PythonFOAM (independent project, with Prof. Romit Maulik, Purdue)
img:
importance: 3
category: research
---

This independent project was proposed by and conducted in consultation with **Prof. Romit Maulik** (original developer of PythonFOAM, School of Mechanical Engineering, Purdue University).

**What it does:**

- Extends the C++ solver and embedded Python layer of PythonFOAM so that a local multimodal LLM reads and interprets residuals and flow-field images during the run
- An asynchronous design keeps the solver running while the model responds; it runs under MPI parallelization, with unit tests and CI

**Contributions upstream:**

- Found a memory-aliasing bug in the original code that corrupted POD modes, fixed it across four solvers, and added verification against pimpleFoam; accepted into the upstream [argonne-lcf/PythonFOAM](https://github.com/argonne-lcf/PythonFOAM) repository
- The LLM coupling was accepted into the upstream repository as an experimental branch

**Tools:** OpenFOAM · PythonFOAM · C++ · Python · MPI · GitHub CI
