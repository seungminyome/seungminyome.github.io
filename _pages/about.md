---
layout: about
title: about
permalink: /
subtitle: >
  M.S. · <a href="https://www.uwyo.edu">University of Wyoming</a> · Energy & Petroleum Engineering

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>syome@uwyo.edu</p>
    <p>Laramie, WY 82072</p>

news: false
selected_papers: false
social: true
---

I build computational models of **fluid–structure interaction**: problems where a deforming solid and a moving fluid cannot be understood separately, because each one sets the boundary condition for the other. I have worked on them at three scales: ship hulls and propellers at Pusan National University and ultrasonic inspection of ship structures at Samsung Heavy Industries, centimetre-scale free-surface waves and cavities at KAIST, and now the sub-millimetre contact between a proppant grain and fracture rock.

**Current work.** I am an M.S. student at the University of Wyoming, advised by [Prof. Soheil Saraji](https://www.uwyo.edu), with a minor in Computer Science in progress. My thesis uses [solids4Foam](https://solids4foam.github.io) (OpenFOAM-based) to model proppant embedment in hydraulic fractures: a spherical grain loaded into Mohr–Coulomb rock and unloaded, with strength and stiffness taken from published Montney siltstone triaxial data and nothing fitted to indentation measurements. The simulations feed dimensionless equations for the depth under load and the residual depth after unloading, which I compare against published Brinell and instrumented-indentation tests; I also traced the mesh dependence of the residual depth to the missing shear-band length scale and added a nonlocal regularization to the solids4Foam plasticity source. Two independent projects run alongside: a test of how often learned priors draw structures that a few-view X-ray scan of an integrated circuit cannot see (proposed by Prof. George Barbastathis, MIT; sole-author manuscript under review at _IEEE Transactions on Computational Imaging_), and an extension of [PythonFOAM](https://github.com/argonne-lcf/PythonFOAM) that lets a local language model read a running CFD simulation (proposed by Prof. Romit Maulik, Purdue; bug fix and experimental branch accepted upstream).

**More.** The full [research statement]({{ '/research/' | relative_url }}) explains how the scale descent happened and where it is going; the [projects]({{ '/projects/' | relative_url }}) page has one page per study, and the [CV]({{ '/cv/' | relative_url }}) has the details. Code is on [GitHub](https://github.com/seungminyome).
