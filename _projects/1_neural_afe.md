---
layout: page
title: Neural Recording AFE (65-nm CMOS)
description: Low-power shared-ramp analog front-end for ultra-scalable extracellular action-potential recording (Imperial MSc Thesis).
img: assets/img/projects/neural_afe_arch.svg
importance: 1
category: research
related_publications: false
---

**MSc Thesis — Imperial College London (Nov 2025 – Sep 2026)**
*Next Generation Neural Interfaces Lab · Advisors: Prof. Timothy G. Constandinou, Dr. Ian Williams*
*Full Title: Low-Power Analogue Front-End Architectures for Ultra-Scalable Neural Recording Channels*

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/neural_afe_arch.svg" title="65-nm CMOS Shared-Ramp Neural Recording AFE Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Mixed-signal partitioning of the proposed 20 kS/s, 1.2 V neural recording channel: pixel-local analog chain, auto-zero comparator, and clock-gated readout paired with globally shared ramp, counter, and frame control resources.
</div>

## Overview

High-density implantable neural interfaces require low-noise extracellular action-potential acquisition (300 Hz–10 kHz) within strict per-channel area and thermal budgets. Before committing to a topology, I built a **MATLAB scalability model** (validated against published front-ends) and pivoted from a multiplexed SAR ADC approach to a **shared-ramp conversion architecture**. Each pixel integrates only compact local sensing, comparison, and serial readout circuits, while the ramp generator, 9-bit counter, and frame controller are amortized across the array.

## Signal Chain &amp; Key Design Choices

- **Capacitively Coupled Instrumentation Amplifier (CCIA):** Fully differential folded-cascode OTA with AC-coupled input to tolerate electrode DC offset and switched-capacitor common-mode feedback (SC-CMFB) clocked at **100 kHz**.
- **2nd-Order Sallen–Key Low-Pass Filter:** Pseudo-resistor active anti-aliasing stage for compact on-chip implementation without large passive resistors.
- **Boxcar Integrator &amp; Charge-Sharing S/H:** Source-degenerated symmetric OTA driving a **10 µs integration window**, placing a sinc rejection notch directly on the **100 kHz SC-CMFB** switching fundamental to suppress ripple before sampling.
- **Output-Sampled Open-Loop Auto-Zero Comparator:** Differential-difference amplifier (DDA) preamplifier paired with a decision inverter and output-sampled auto-zeroing, cutting comparator offset standard deviation from **6.39 mV to 16.5 µV** (Monte Carlo).
- **Pixel-Local Digital Control &amp; Readout:** Synthesized and routed in 65-nm standard cells (Cadence Genus, Innovus) with clock gating on the 9-bit code bank to eliminate idle switching.

## Root-Cause Debugging Highlights

1. **Analog Distortion &amp; Leakage Diagnosis:** Initial end-to-end FFT verification showed high distortion (**−34.6 dB THD**). Using systematic stage-bypass tests, I isolated the dominant nonlinearities to the `gm`-cell and an asymmetric single-port input auto-zeroing scheme (earlier PVT checks had also revealed SF/FF low-VDD switch-leakage drift). Adding **source degeneration** and redesigning to **output-sampled open-loop auto-zeroing** brought distortion down to the thermal-noise-limited floor.
2. **Digital Power Optimization:** Initial RTL synthesis and place-and-route yielded **2.75 µW** (**2.09 µW** post-layout with activity). Profiling traced **99.5%** of dynamic power to idle sequential registers. Adding integrated clock gating (ICG) on the 9-bit code bank reduced gated toggles by **71.2%**, lowering estimated digital power from **2.7 µW to 1.2 µW** (**11 flip-flops and 1 ICG cell** in **117 µm²**, DRC and connectivity clean).

## Verification Results (Pre-Silicon)

| Metric | Final Thesis Result |
| --- | --- |
| Technology / Supply | 65-nm CMOS / 1.2 V |
| Target Band / Sampling Rate | 300 Hz–10 kHz (AP) / 20 kS/s |
| Digitization | 9-bit shared-ramp conversion |
| System Gain (1 kHz) | **43.2 dB** |
| Decoded Input-Referred Noise (IRN) | **5.4 µV RMS** |
| FS-Normalized SNDR (1 kHz, 1 mVpp) | **40.4 dB** |
| THD / SFDR (1 kHz, 1 mVpp) | **0.36% / 50.1 dB** |
| Comparator Offset σ | **6.39 mV → 16.5 µV** |
| Pixel Analog Power | **3.42 µW / ch** |
| Preliminary Analog Area | **0.0030 mm² / ch** |
| Local Digital Block | **117 µm²** (11 DFF, 1 ICG; 71.2% toggle saving) |

## Selected Design &amp; Verification Figures

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/neural_afe_layout.png" title="Preliminary Pixel Layout Floorplan" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Preliminary 65-nm pixel floorplan (53 µm width) showing the analog CCIA blocks above the routed local digital block.
        </div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/neural_afe_comparator_pvt.png" title="Comparator Offset PVT Corner Trends" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Design-review PVT corner study (TT/FF/SS/FS/SF, 0–75 °C, 1.1–1.3 V) of the auto-zero comparator input offset voltage (ideal-switch baseline vs. ±8 LSB spec).
        </div>
    </div>
</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/neural_afe_4pixel_recon.png" title="4-Pixel Shared-Ramp System Reconstruction" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Four-pixel shared-ramp verification at 20 kS/s reconstructing an action-potential waveform (Pixel 0) and sine inputs (Pixels 1–3) after −6 LSB comparator-delay compensation.
        </div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/neural_afe_fft_noiseless.png" title="Noiseless Coherent 9-Bit FFT Check" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Post-optimization noiseless 9-bit coherent FFT check (THD −52.63 dBc, 0.233%), isolating conversion linearity prior to the final noisy end-to-end thesis results above.
        </div>
    </div>
</div>
