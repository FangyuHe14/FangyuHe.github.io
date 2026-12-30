---
layout: page
title: Complex Impedance Analyzer
description: Jan 2026 – Mar 2026 · 100 Hz–100 kHz mixed-signal PCB impedance analyzer with ABB, synchronous I/Q demodulation, and STM32 calibration.
img: assets/img/projects/impedance_analyzer_arch.svg
importance: 3
category: coursework
related_publications: false
---

**Coursework Project — Imperial College London (Jan 2026 – Mar 2026)**
*2-Person Team (with Dingli Zhang) · Primary Role: Analog Circuit Design, SPICE, PCB Layout, Assembly &amp; Bench Testing*

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/impedance_analyzer_arch.svg" title="Mixed-Signal Complex Impedance Analyzer Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    End-to-end hardware/firmware architecture: AD9833 DDS excitation, AD8065 6-range auto-balancing bridge with Schmitt-trigger saturation detection, 0°/90° synchronous I/Q vector-ratio detector, and STM32 closed-loop acquisition and calibration.
</div>

## System Architecture

This instrument measures complex impedance $Z_x = R_r \cdot (V_x / V_r)$ across **100 Hz – 100 kHz** by combining an **auto-balancing bridge (ABB)**, **vector-ratio detection (VRD)**, **synchronous I/Q demodulation**, and **STM32 digital processing** into a low-cost custom PCB (£27.13 component BOM per board).

- **DDS Excitation:** AD9833 programmable sine-wave generator (25 MHz reference, ~0.0931 Hz frequency step) with selectable amplitude and excitation filtering.
- **6-Range Auto-Balancing Bridge:** AD8065 core transimpedance stage with six switched feedback ranges (`A2/A1/A0`) to sustain linear dynamic range across decades of DUT impedance, monitored by a **Schmitt-trigger saturation detector** wired to the STM32 EXTI interrupt.
- **Synchronous I/Q Demodulator:** Switch-based quadrature mixer driven by phase-coherent **0° / 90°** square-wave references, followed by post-mix low-pass filtering and ADC level shifting.
- **Closed-Loop Firmware &amp; PC UI:** Synchronized dual-channel ADC sampling, interrupt-driven auto-ranging, offset/open calibration, dynamic **beat-frequency phase derotation** (compensating clock-domain mismatch and DDS quantization up to ~1.5 Hz at 100 kHz), R/C/L least-squares fitting, log-log plots, and CSV export.

## Bench Validation &amp; Simulation Summary

| Metric | Result |
| --- | --- |
| Operating Frequency Band | **100 Hz – 100 kHz** |
| Simulated Impedance Coverage | 10 Ω – 1 MΩ (−90° to +90°) |
| Bench-Validated Resistors | **100 Ω – 1 MΩ** |
| Resistor Error (Main Range) | **1.39% – 2.53%** |
| Worst-Case Resistor Error | **6.96%** at 100 Ω |
| Bench-Validated Capacitors (nF) | Within **±3.64%** |
| Per-PCB Component BOM | **£27.13** |

*My main contributions focused on the analog front-end circuit design, SPICE simulations, PCB layout, assembly, and bench characterization, alongside minor contributions to firmware integration; Dingli Zhang focused on system architecture, analysis, and STM32 DSP algorithms.*
