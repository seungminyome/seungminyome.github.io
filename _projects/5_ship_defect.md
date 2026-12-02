---
layout: page
title: Ship Structural Defect Detection via Autoencoder
description: Autoencoder-based anomaly detection for ultrasonic inspection of ship structures, trained on signals from sound structure only (Samsung HI)
img:
importance: 7
category: research
---

The KCS project taught me that CFD gives you a flow field. This project taught me what that flow field does to the structure over time.

As a mechanical engineer intern at **Samsung Heavy Industries Laboratory**, I developed an autoencoder for anomaly detection in ultrasonic inspection of ship structures. The question was simple: given ultrasonic signals from a structure, can you tell when something is wrong?

**Method:** the autoencoder is trained only on signals from sound structure. At inference, reconstruction error above a threshold flags anomalies, so no labeled defect examples are needed during training. This makes the approach robust to novel defect types not seen during training.

**What this taught me:** the model could tell you _that_ something changed; it could not tell you _why_ it changed or at what scale the change originated. One of the flagged anomalies turned out to be a weld fatigue crack, a failure that starts at a scale far below the hull. That asymmetry between a detectable macroscale symptom and an invisible microscale cause was the observation that redirected my research toward smaller scales. Data-driven methods are powerful exactly where physics-based models are intractable — but knowing when you are in that regime requires understanding the physics well enough to recognize its limits.

**Tools:** MATLAB · Python · autoencoder · ultrasonic inspection signals

---

This was an internship at Samsung Heavy Industries, the first time I worked with inspection data from real ship structures rather than a classroom dataset. The moment one flagged anomaly turned out to be a weld fatigue crack, the detection stopped feeling like an achievement and started feeling like a question. The model knew something had changed. I didn't know what, or why, or at what scale it had started.

I didn't have a name for the field I was being pulled toward yet. Fluid forces act on the hull; the hull responds; the response accumulates into structural change. The fluid and the structure are not two separate problems — they are the same problem told from two sides. I would spend the next two years at KAIST learning what that meant in practice.

**Tools:** MATLAB · Python · autoencoder · ultrasonic inspection signals
