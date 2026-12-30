---
layout: page
title: Microfluidic SIW Liquid Sensor
description: Aug 2024 – May 2025 · Slot-ring TE101 SIW microfluidic liquid sensor with VNA-free AD8302 readout (Beijing Excellent Bachelor's Thesis 2025).
img: assets/img/projects/siw_microfluidic_sensor.svg
importance: 4
category: research
related_publications: false
---

**BEng Thesis — Beijing University of Posts and Telecommunications (Aug 2024 – May 2025)**
*School of Electronic Engineering · Advisor: Assoc. Prof. Zhijiao Chen*
*Honor: **Excellent Bachelor's Thesis of Beijing Municipality (2025)** · [LaTeX Source Repository](https://github.com/FangyuHe14/BUPTBachelorThesis)*

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/siw_microfluidic_sensor.svg" title="Slot-Ring SIW Microfluidic Sensor and AD8302 Readout" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Top-level topology of the fabricated TE<sub>101</sub>-mode slot-ring SIW resonant-cavity sensor on Rogers 4350B paired with the proposed VNA-free AD8302 gain/phase detector and MATLAB quadratic regression inversion.
</div>

## Motivation

Conventional microwave dielectric characterization relies on bulky, expensive vector network analyzers (VNAs), restricting measurements to laboratory benches. This thesis designs both a **high-sensitivity planar microfluidic cavity sensor** and a **VNA-free RF gain/phase readout scheme** capable of recovering a liquid's complex permittivity ($\varepsilon_r$, $\tan\delta$) from two DC voltages.

## Electromagnetic Design &amp; Optimization (HFSS)

- Analyzed resonant modes and dielectric perturbation theory in a single-cavity **substrate-integrated waveguide (SIW)** filter; selected the **TE<sub>101</sub> mode** (over TE<sub>102</sub>) due to its stronger peak electric field at the cavity center.
- Introduced a **split slot-ring aperture** on the top copper plane to redirect surface currents and concentrate the electric field around the central microfluidic sample hole, lowering the resonance from ~2.5 GHz to ~1.8 GHz while maintaining better than −20 dB return loss.
- Compared with the unloaded cavity, the slot-ring sensor achieved **5.58 MHz/Δε<sub>r</sub>** simulated permittivity sensitivity (**+13.75%** improvement) and **2.96× higher loss-tangent sensitivity**.

## Fabrication, Bench Validation &amp; Parameter Inversion

- **Prototype Fabrication:** Fabricated on **Rogers 4350B** substrate ($\varepsilon_r = 3.44$, $\tan\delta = 0.004$, $h = 0.762\text{ mm}$).
- **VNA Measurements:** Characterized nine **isopropanol–water mixtures** on an **AV3656A VNA**. Measured responses closely tracked full-wave trends (with a minor ~150 MHz downward frequency shift from fabrication tolerances), yielding **5.5 mV** magnitude sensitivity and **0.65°** phase sensitivity per 1% concentration change.
- **VNA-Free Readout &amp; Regression:** Proposed an **AD8302 RF gain/phase detector** front-end to convert transmission magnitude ratio and phase shift directly into two DC voltages, and trained **bivariate quadratic regression models in MATLAB** to invert $(\varepsilon_r, \tan\delta)$.

## Summary Metrics

| Parameter | Result |
| --- | --- |
| Substrate | Rogers 4350B ($h = 0.762\text{ mm}$, $\varepsilon_r = 3.44$) |
| Sensing Mode | TE<sub>101</sub> with slot-ring field concentration |
| Permittivity Sensitivity (HFSS) | **5.58 MHz/Δε<sub>r</sub>** (+13.75% vs. baseline cavity) |
| Loss-Tangent Sensitivity (HFSS) | **2.96×** higher than baseline cavity |
| Bench Sensitivity (9 IPA–H₂O mixtures) | **5.5 mV** and **0.65°** per 1% concentration |
| Mean Rel. Error — $\varepsilon_r$ (AD8302 model) | **0.81%** |
| Mean Rel. Error — $\tan\delta$ (AD8302 model) | **3.08%** |
