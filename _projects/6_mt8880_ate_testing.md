---
layout: page
title: MT8880 ATE Mixed-Signal Testing
description: Apr 2024 – Jun 2024 · AC/DC and functional characterization of an MT8880 DTMF transceiver on a Sinodyne ST3020 ATE platform (CICIEC).
img: assets/img/projects/mt8880_ate_test.svg
importance: 5
category: coursework
related_publications: false
---

**National College Students IC Innovation and Entrepreneurship Competition (CICIEC) · Apr 2024 – Jun 2024**
*Role: Core Member · Platform: Sinodyne ST3020 Automated Test Equipment*

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/mt8880_ate_test.svg" title="MT8880 ATE Mixed-Signal Verification Flow" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Automated mixed-signal testbench connecting the Sinodyne ST3020 ATE to the MT8880 integrated DTMF transceiver via a custom Altium Designer application and loadboard PCB.
</div>

## Overview

Mixed-signal integrated circuits require coordinated parametric and functional verification across both digital microprocessor buses and analog audio paths. In this national IC competition project, our team built a hardware/software test flow for the **MT8880 Integrated DTMF Transceiver** on the **Sinodyne ST3020 ATE platform**.

## Key Contributions

- **Device &amp; Test-Spec Analysis:** Thoroughly analyzed the MT8880 datasheet, microprocessor register interface, dual-tone transmit/receive paths, and key **AC/DC electrical specifications** (supply current, logic thresholds, timing, and tone frequency accuracy).
- **ST3020 ATE Operation:** Developed familiarity with the ST3020 automated testing platform (PMU force/measure, digital pattern generation, and analog stimulus/capture resources).
- **Custom Test PCB Design:** Designed and fabricated **Altium Designer** application and loadboard PCBs providing power decoupling, crystal oscillator circuitry, impedance matching, and accessible probe headers for clean DUT interfacing.
