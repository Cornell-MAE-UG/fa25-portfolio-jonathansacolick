---
layout: project
title: Fluid-Mechanical Dissection
description: Inside a two-stage rotary vane vacuum pump — teardown, gas compression, dimensional analysis.
image: /assets/images/fluids/pump-overview.jpg
imagealt: Rotary vane vacuum pump on the laboratory bench before disassembly.
technologies: [Fluid Mechanics, MAE 3230, Positive Displacement Pumps, Dimensional Analysis]
---

<style>
.fluid-report { max-width:980px; margin:2rem auto 3rem; color:#202a35; font:1.08rem/1.72 Georgia,"Times New Roman",serif; }
.fluid-report h2,.fluid-report h3 { color:#17324d; font-family:system-ui,sans-serif; line-height:1.3; margin-top:2rem; }
.fluid-report h2 { border-bottom:1px solid #d6dde4; padding-bottom:.4rem; }
.fluid-report figure { margin:1.5rem 0; }
.fluid-report figure img { display:block; max-width:100%; max-height:600px; width:auto; height:auto; margin:auto; }
.fluid-report figcaption { font:.94rem/1.5 system-ui,sans-serif; color:#4c5966; margin-top:.65rem; }
.fluid-report table { width:100%; border-collapse:collapse; font:.94rem/1.5 system-ui,sans-serif; margin:1.5rem 0; }
.fluid-report td,.fluid-report th { border:1px solid #d4dce3; padding:.7rem; vertical-align:top; }
.fluid-report th { background:#f1f4f6; }
.fluid-report .equation { overflow-x:auto; margin:1.25rem 0; text-align:center; }
.fluid-report .video-container { aspect-ratio:16/9; width:100%; background:#111; }
.fluid-report iframe { width:100%; height:100%; border:0; }
.fluid-report a { overflow-wrap:anywhere; }
@media(max-width:700px) { .fluid-report { font-size:1rem; } .fluid-report table { display:block; overflow-x:auto; } }
</style>
<script>
window.MathJax = { tex: { inlineMath: [['\\(','\\)']], displayMath: [['\\[','\\]']] }, svg: { fontCache: 'global' } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script>

<div class="fluid-report" markdown="1">

## Inside a two-stage rotary vane vacuum pump

For our MAE 3230 fluid-mechanical dissection, our team opened a rotary vane vacuum pump and connected its construction to positive displacement pumping, gas compression, and dimensional analysis. The planning materials identify the pump as a Pfeiffer/Adixen/Alcatel Pascal 2010 SD. Our teardown exposed the eccentric rotor, spring-loaded vanes, unequal stage widths, and exhaust valves that make the pumping cycle possible.

**Project team:** Jonathan Sacolick, Calvin Pang, Eric Luo, Ryan Sigler, and Liz Tipton. Measurements and original calculations below come from our shared planning document and final presentation.

## Final project video

Watch the complete five-minute presentation, including the dissection and fluid mechanics discussion. Select Play to begin; the player does not autoplay.

<div class="video-container">
<iframe src="https://drive.google.com/file/d/1Qz4wM8NKiSuU43aB_W6LPaodxsgpPWr8/preview" title="Final MAE 3230 fluid-mechanical dissection: rotary vane vacuum pump, five minutes" allow="autoplay; fullscreen" allowfullscreen></iframe>
</div>

[Open the final video in Google Drive](https://drive.google.com/file/d/1Qz4wM8NKiSuU43aB_W6LPaodxsgpPWr8/view). A written explanation of the mechanism and calculations follows below.

## How the mechanism pumps gas

An electric motor turns a rotor mounted off-center inside a circular bore. The vanes slide radially and maintain contact with the housing as the available distance changes. Spaces bounded by the rotor, housing, and vanes expand at the inlet, isolate a parcel of gas, and then shrink to compress and discharge it. This is a **positive displacement pump**: it transports gas through cyclic changes in enclosed volume.

<figure>
<img src="{{ '/assets/images/fluids/eccentric-rotor.png' | relative_url }}" alt="Opened chamber with the eccentric rotor and crescent-shaped working space outlined." loading="lazy">
<figcaption>The presentation’s annotated teardown photograph highlights the working region around the eccentric rotor.</figcaption>
</figure>

The teardown revealed spring-loaded vanes and oil used for sealing. The spring-loaded vanes maintain contact with the eccentric housing as the distance between the rotor and chamber changes. The planning document also identifies a motor cooling fan and housing fins. The two stages operate in series: a larger low-pressure stage feeds a narrower high-pressure stage. Exhaust valves control discharge and limit reverse flow.

<figure>
<img src="{{ '/assets/images/fluids/two-stages.jpg' | relative_url }}" alt="Disassembled pump with two chambers and separating plates arranged along the shaft." loading="lazy">
<figcaption>Team teardown photograph: the stages have similar bore and rotor diameters but different axial widths.</figcaption>
</figure>

<figure>
<img src="{{ '/assets/images/fluids/exhaust-valves.png' | relative_url }}" alt="Two spring-loaded exhaust valve assemblies exposed during disassembly." loading="lazy">
<figcaption>Exhaust valve assemblies exposed during the dissection, from the final presentation.</figcaption>
</figure>

## Measurements and operating inputs

| Quantity | Source value | Interpretation |
| --- | --- | --- |
| Chamber diameter, \\(D\\) | 2.67 in = 67.82 mm | Measured geometry, slide 7 |
| Rotor diameter, \\(d\\) | 1.97 in = 50.04 mm | Measured geometry, slide 7 |
| Low-pressure stage width, \\(h_1\\) | 1.58 in = 40.13 mm | Measured geometry, slide 7 |
| High-pressure stage width, \\(h_2\\) | 1.10 in = 27.94 mm | Measured geometry, slide 7 |
| Nominal pumping speed, \\(Q\\) | 11.6 m³/h ≈ 0.00322 m³/s | Source rating at 60 Hz |
| Shaft speed | 1,800 rpm = 30 rev/s ≈ 188.5 rad/s | Source rating at 60 Hz |
| Temperature | 338 K (about 65 °C) | Assumed operating temperature |
| Pressure scenario | \\(p_{in}=0.2\\) kPa; \\(p_{out}=50\\) kPa | Slide 8 / stage calculation inputs |

The [2010 SD service data sheet](https://www.ajvs.com/library/AJVS_Pfeiffer_Adixen_Pascal_2010_SD_Rotary_Vane_Pump_Service_and_Repair.pdf) independently lists 11.6 m³/h and 1,800 rpm at 60 Hz.

## Displacement and the two-stage estimate

The cross-sectional area outside the rotor is:

<div class="equation">\[A_c=\frac{\pi}{4}(D^2-d^2)\approx16.46\ \mathrm{cm^2}.\]</div>

The team multiplied this area by each stage width and 30 rev/s:

<div class="equation">\[V_1=A_ch_1\approx66.05\ \mathrm{cm^3},\quad V_2=A_ch_2\approx45.98\ \mathrm{cm^3},\]</div>
<div class="equation">\[Q_1\approx1.98\times10^{-3}\ \mathrm{m^3/s},\quad Q_2\approx1.38\times10^{-3}\ \mathrm{m^3/s}.\]</div>

These geometric displacement estimates use the measured chamber and rotor diameters, the stage widths, and the rotation rate.

For steady ideal-gas flow at equal stage temperatures, mass conservation gives:

<div class="equation">\[\dot m=\frac{p_{in}Q_1}{RT}=\frac{p_{inter}Q_2}{RT},\qquad \frac{p_{inter}}{p_{in}}=\frac{Q_1}{Q_2}=\frac{h_1}{h_2}\approx1.436.\]</div>

Using the presentation’s inlet pressure of 0.2 kPa and outlet pressure of 50 kPa gives \\(p_{inter}\approx0.287\\) kPa, \\(\Delta p_1\approx0.087\\) kPa, and \\(\Delta p_2\approx49.71\\) kPa.

The two stages operate in series to achieve a greater overall pressure difference. Their different widths mean they are not geometrically similar, so the project does not directly apply homologous pump relations to compare them. The final presentation also notes that the 1.436 pressure ratio breaks down at extremely low inlet pressure.

## Dimensionless analysis

### Reynolds number

The project estimates the inlet velocity from a 26 mm port diameter and \\(Q=0.0032\\) m³/s:

<div class="equation">\[U=\frac{4Q}{\pi D_{port}^2}\approx6.03\ \mathrm{m/s},\qquad Re=\frac{\rho U D_{port}}{\mu}.\]</div>

The planning calculation uses a density of 0.2577 kg/m³ at 338 K and a viscosity of \\(2.021\times10^{-5}\\) Pa·s, giving:

<div class="equation">\[Re=\frac{0.2577\times6.027\times0.026}{2.021\times10^{-5}}\approx1998.\]</div>

The team used the ideal gas equation to estimate density and Sutherland’s method to estimate air viscosity at the operating temperature.

### Specific speed

The project calculates dimensionless specific speed using a rotation rate of 188.5 rad/s, flow rate of 0.0032 m³/s, density of 0.2577 kg/m³, and an assumed stage pressure difference of 25 kPa:

<div class="equation">\[N_s=\frac{\omega\sqrt Q}{(\Delta p/\rho)^{3/4}}=\omega\sqrt Q\left(\frac{\rho}{\Delta p}\right)^{3/4}\approx1.94\times10^{-3}.\]</div>

The planning document assumes the stages contribute roughly equally to the pressure difference for this calculation. The team interprets the low specific speed as consistent with the low volumetric flow and high pressure rise needed for vacuum pumping.

### Mean free path and Knudsen number

The final presentation lists a mean free path of approximately 16 mm and a characteristic dimension of approximately 13 mm:

<div class="equation">\[Kn=\frac{\lambda}{L}\approx\frac{16\ \mathrm{mm}}{13\ \mathrm{mm}}\approx1.22.\]</div>

The presentation’s modeling assumptions include an ideal gas, mean flow, and steady-state operation. The figures here retain the team’s reported analysis.

## What the dissection demonstrated

The dissection connected the pumping cycle to concrete design choices: eccentricity creates changing gas volumes, sliding vanes and oil provide sealing, and the two stages generate the overall pressure difference. Measuring the internal geometry allowed us to estimate displacement, compare the stage widths, and relate the physical device to the fluid mechanics concepts studied in MAE 3230.

## Project sources

- [Latest planning document](https://docs.google.com/document/d/1cVbA03gJx1VEJjx9zWJRc8az6VBXwjE4vAHT0Dn0n90/edit): mechanism notes, assumptions, and original calculations.
- [Final presentation](https://docs.google.com/presentation/d/1zZq7CzCOxOICdbN7Jolzd7awLarLVn99AhPhq1aa3zE/edit): measurements, analysis, and the team’s teardown photographs reproduced here.
- [Final five-minute video](https://drive.google.com/file/d/1Qz4wM8NKiSuU43aB_W6LPaodxsgpPWr8/view): `FluidMechanical_dissection.mp4`, added December 7, 2026. The separate 2:09 YouTube teardown is not the final presentation.

The planning document and slides may require school-account access.

</div>
