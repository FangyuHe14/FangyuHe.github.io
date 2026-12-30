---
layout: page
title: 8-Bit Segmented Current-Steering DAC
description: Jan 2026 – Mar 2026 · 10 kS/s 4+4 segmented CSDAC in GPDK45 with SPI receiver, common-centroid layout, and Miller TIA.
img: assets/img/projects/csdac_arch.svg
importance: 2
category: coursework
related_publications: false
---

**Coursework Project — Imperial College London (2026)**
*Full-Custom Analog/Mixed-Signal IC Flow: Schematic · Layout (DRC/LVS Clean) · Post-Layout Extraction*

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/csdac_arch.svg" title="8-Bit Segmented Current-Steering DAC Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Block diagram of the 8-bit 10 kS/s segmented current-steering DAC in GPDK45 (1.0 V supply), combining a 4-bit thermometer MSB segment, 4-bit binary LSB segment, on-chip SPI receiver, β-multiplier bias, and two-stage Miller-compensated TIA.
</div>

## Architecture &amp; Circuit Design

- **4 + 4 Segmented Core:** Four LSBs drive binary-weighted current sources, while four MSBs pass through a 4-to-15 thermometer decoder to guarantee monotonicity across major carries and reduce switching glitch energy without the routing overhead of a fully unary array.
- **Current-Steering Cells:** **256 identical unit current sources** ($I_{\text{unit}} = 100\text{ nA}$, $I_{\text{FS}} = 25.6\text{ µA}$). Because the 1.0 V GPDK45 supply leaves insufficient headroom for cascoding, long-channel devices (**500 nm / 3 µm**) raise output impedance, while minimum-area differential switches (**300 nm / 120 nm**) minimize charge injection and tail-node parasitics.
- **On-Chip SPI Receiver &amp; Biasing:** CS-gated serial clock feeds an 8-bit shift register and LDAC-controlled hold latches; a shared **$\beta$-multiplier** generates both the 100 nA current reference and the 500 mV TIA common-mode reference.
- **Two-Stage Miller TIA Output Stage:** Converts differential core current into a single-ended voltage swing (**90 mV – 920 mV**) with feedback network $R_F \approx 28.4\text{ k}\Omega$, $R_B \approx 31.6\text{ k}\Omega$, and a balancing resistor $R_T$ on the complementary branch.

## Custom Layout &amp; Verification

- **Total Silicon Area:** **90 µm × 95 µm (0.0085 mm²)**, verified **DRC and LVS clean**.
- **Matching Strategy:** Arranged the 256 current sources (19 groups) in a **common-centroid array surrounded by dummy transistors** with symmetric routing; applied common-centroid and interdigitation to the TIA input pair and current mirrors. (Deep N-well guard rings were omitted as GPDK45 does not provide deep N-well for NMOS.)
- **Pre- vs. Post-Layout Analysis:** Pre-layout simulation achieved **DNL within ±0.4 LSB** and **INL within ±0.7 LSB**. Post-layout extraction confirmed **monotonicity** (DNL > −1 LSB across all codes) and reduced mid-code glitch spike from thermometer segmentation, while revealing systematic curvature (**INL ≈ ±2 LSB** near supply rails) caused by TIA output-stage headroom limits and routing parasitics reducing loop gain and virtual-ground stiffness.

## Key Specifications

| Metric | Value |
| --- | --- |
| Process / Supply | GPDK45 (45-nm CMOS) / 1.0 V |
| Resolution / Update Rate | 8-bit (4 therm. MSB + 4 bin. LSB) / 10 kS/s |
| Full-Scale Current / Output Swing | 25.6 µA (256 × 100 nA) / 90 mV – 920 mV |
| Pre-Layout DNL / INL | **±0.4 LSB / ±0.7 LSB** |
| Post-Layout Linearity | Monotonic; **INL ≈ ±2 LSB** near rails |
| Layout Area / Sign-Off | **0.0085 mm²** · DRC &amp; LVS clean |
