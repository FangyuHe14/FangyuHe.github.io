---
layout: page
title: Transformer Oil Cavity Filter Sensor
description: Oct 2023 – Jun 2024 · Quadruplet coupled-cavity microwave filter for inline transformer oil permittivity monitoring (BUPT Innovation Program).
img: assets/img/projects/transformer_oil_filter.svg
importance: 6
category: research
related_publications: false
---

**BUPT College Students' Innovation and Entrepreneurship Training Program (Oct 2023 – Jun 2024)**
*Role: **Team Leader** · Advisor: Assoc. Prof. Zhijiao Chen · Project ID: 202302037*

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/transformer_oil_filter.svg" title="Oil-Filled Quadruplet Coupled-Cavity Filter Sensor" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Conceptual topology of the sealed oil-filled quadruplet cavity filter sensor and its illustrative passband-shift response under transformer-oil permittivity variation ($\varepsilon_r \approx 2.2$).
</div>

## Problem &amp; Approach

Insulation degradation accounts for over 70% of power transformer failures, yet conventional dissolved-gas analysis requires manual offline oil extraction. As team leader, I led the study of a **dielectric-filled metallic cavity filter sensor** that integrates cleanly into oil pipelines, maintains electromagnetic shielding and high power-handling capability, and tracks permittivity changes through passband frequency shift.

## Key Technical Work

- **Coupling-Matrix Synthesis:** Used **CST Filter Designer** to synthesize a **quadruplet coupled-resonator topology** with cross-coupling between non-adjacent cavities to introduce a finite transmission zero (TZ).
- **Full-Wave Optimization (HFSS):** Modeled the sealed rectangular cavity resonators and dielectric-wrapped feeding probe (improving high-voltage breakdown margin while narrowing bandwidth) for transformer oil ($\varepsilon_r \approx 2.2$).
- **Project Leadership:** Coordinated literature survey, task division across the three-student team, milestone reviews, and the final project report.

## Simulated Filter Performance

| Parameter | Result |
| --- | --- |
| Topology | Oil-filled quadruplet coupled-cavity filter |
| Fractional Bandwidth (FBW) | **5%** |
| Stopband Attenuation | **−40 dB** (via finite transmission zero) |
| Target Medium | Transformer insulating oil ($\varepsilon_r \approx 2.2$) |
| Design Tools | CST Filter Designer, ANSYS HFSS |
