---
title: " "
permalink: /research/
layout: opera
---

# Research

**OPERA does open computational earth and climate science, in the context of climate change.**

Our group studies key environmental and climate processes across the **atmosphere**, the **ocean** and the **cryosphere**, with methods rooted in numerical modelling, data science and open science.

## Why we work the way we work

Computational earth and climate science is going through a period of methodological renewal. The physical models built and maintained by international communities over decades — models like NEMO, WRF-Chem, LMDZ or GEOS-Chem — remain the backbone of our understanding of the climate system and of the projections that inform society. Meanwhile, a growing family of methods — machine learning, emulation, hybrid modelling, differentiable programming — opens complementary ways of learning from the ever-richer wealth of observations and simulations.

These approaches are sometimes portrayed as rivals. Our day-to-day experience is different, and more interesting: **they need each other.** Data-driven methods gain physical credibility and the ability to extrapolate when they are grounded in process understanding; process-based models gain accuracy, calibration and new observational constraints when they embrace learning components. Many of the most promising developments of our field — hybrid climate models, learned parameterisations, neural data assimilation — live exactly at this interface.

**OPERA is deliberately built along this interface.** Part of the group contributes to community models; another part develops differentiable Earth system tools and machine-learning components, including satellite calibration/validation and simulation-based inference; and much of our work consists precisely in making them meet — coupling machine-learning components into community models, calibrating them, and learning from data. We also explore how recent AI tools can assist scientists in their daily research practice.

Rather than a choice between traditions, we see our group as a small laboratory of methodological convergence: the full spectrum of approaches is practiced here side by side, their interactions are studied as an object of research, and young scientists can learn all of them.

## Research themes

Three components of the Earth system, studied **in the context of climate change** — from process understanding to models, data and predictions.

{% include cards_grid.html items=site.data.themes %}

## Advancing computational methods

We develop, calibrate and evaluate process-based community models; we explore data-driven and hybrid approaches; and we rethink the design of the numerical systems that carry our science.

{% include cards_grid.html items=site.data.methods %}

## Emerging activities

Beyond our core themes, the group is opening new application domains:

- **Paleomagnetism** — with Facundo Sapienza's arrival, OPERA welcomes research on statistical modelling of paleomagnetic and gravity data, in the SIDERAL project.

## Open science

Everything above comes with a commitment to **open source and reproducibility**: our in-house software is developed on [GitHub](https://github.com/IGE-OPERA), our experiment descriptions are reproducible by design, and we regularly assess the reproducibility of the science we publish.

<section class="opera-band opera-band--cta">

  <h2 class="opera-band__title">Open science, open tools, open group.</h2>
  <p class="opera-band__actions">
    <a href="{{ '/publications/' | relative_url }}" class="btn btn--primary btn--large">Our publications</a>
    <a href="{{ '/software/' | relative_url }}" class="btn btn--outline btn--large">Our software</a>
  </p>

</section>
