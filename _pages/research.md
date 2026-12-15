---
title: " "
permalink: /research/
layout: opera-home
excerpt: "Open computational earth and climate science research"
---

<section class="opera-page-header">

  <h1 class="opera-page-header__title">Research</h1>

  <p class="opera-page-header__lead">
    OPERA does open computational earth and climate science, in the context of climate change.
  </p>
  <p class="opera-page-header__lead">
    The group is built as a <strong>space for interdisciplinary science</strong>: people from
    <strong>geosciences</strong>, <strong>observations</strong>, <strong>artificial intelligence</strong>,
    <strong>computer science</strong> and <strong>applied mathematics</strong> work side by side, learn from
    each other, and build together the numerical systems that carry climate research.
  </p>

  <figure class="opera-page-header__figure">
    <img src="{{ '/assets/images/research/multidisciplinarity.svg' | relative_url }}"
         alt="People from geosciences, observations, artificial intelligence, computer science and applied maths converging into a shared OPERA workspace">
    <figcaption>A shared workspace where disciplines meet.</figcaption>
  </figure>

</section>

<section class="opera-section opera-section--themes">

  <h2 class="opera-section__title">Research themes</h2>
  <p class="opera-section__lead">
    Three components of the Earth system, studied <strong>in the context of climate change</strong> —
    from process understanding to models, data and predictions.
  </p>

  {% include cards_grid.html items=site.data.themes %}

</section>

<section class="opera-section opera-section--methods">

  <h2 class="opera-section__title">Advancing computational methods</h2>
  <p class="opera-section__lead">
    We develop, calibrate and evaluate process-based community models; we explore data-driven and
    hybrid approaches; and we rethink the design of the numerical systems that carry our science.
  </p>

  {% include cards_grid.html items=site.data.methods %}

</section>

<section class="opera-band opera-band--emerging">

  <h2 class="opera-band__title">Emerging activities</h2>
  <p class="opera-band__text">
    Beyond climate, OPERA is opening a new domain: statistical modelling for
    <strong>paleomagnetism</strong>, with
    <a href="{{ '/people/' | relative_url }}">Facundo Sapienza</a> and the SIDERAL project.
  </p>

</section>

<section class="opera-section opera-section--open">

  <h2 class="opera-section__title">Open science</h2>
  <p class="opera-section__lead">
    Everything above comes with a commitment to <strong>open source and reproducibility</strong>:
    our in-house software is developed on
    <a href="https://github.com/IGE-OPERA" target="_blank" rel="noopener">GitHub</a>, our experiment
    descriptions are reproducible by design, and we regularly assess the reproducibility of the
    science we publish.
  </p>

</section>

<section class="opera-band opera-band--cta">

  <h2 class="opera-band__title">Open science, open tools, open group.</h2>
  <p class="opera-band__actions">
    <a href="{{ '/publications/' | relative_url }}" class="btn btn--primary btn--large">Our publications</a>
    <a href="{{ '/software/' | relative_url }}" class="btn btn--outline btn--large">Our software</a>
  </p>

</section>
