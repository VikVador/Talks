---
marp: true
theme: reef
paginate: true
math: mathjax
lang: en
title: Diagnostics of the Black Sea Operational System
author: Victor Mangeleer
style: |
  .caption strong { color: #0072b2; }
  section::after { content: attr(data-marpit-pagination) ' / 17'; }
  .appno { position: absolute; right: var(--margin); bottom: 24px; font-size: 12px; color: var(--primary); }
---

<!-- _class: title -->
<!-- _paginate: false -->

<video class="bg" src="../../media/title/background.mp4" poster="../../media/title/poster.jpg" autoplay loop muted playsinline></video>

<div class="anim-credit">Credits: Gilles Louppe</div>

<div class="t">Diagnostics of the<br>Black Sea Operational<br>System</div>

<div class="info">
<div class="presenter">
<b>PRESENTED BY</b>
<span class="name">Victor Mangeleer<sup>1–4</sup></span>
</div>
<div class="credits">
<b>IN AFFILIATION WITH</b>
Modelling for Aquatic Systems<sup>1</sup>, Science with AI Laboratory<sup>2</sup>,<br>
University of Liège<sup>3</sup>, New York University<sup>4</sup>.
</div>
</div>

---

<img class="uni uliege" src="../../logos/uliege.png">

# Introduction

The Copernicus Marine Service documents the quality of its Black Sea forecasts, but never as a function of the lead time: we **computed this quality for each lead time**, comparing the forecast to the reanalysis, both produced with the NEMO-BAMHBI model, and both of them to observations.

---

A first set of experiments compares the **forecast** to the **reanalysis**, and a second set compares the forecast and the reanalysis to the **observations**; in both, the **persistence** and the **climatology** serve as *baselines*.

<div class="footnote">Credits: <a href="https://doi.org/10.1080/1755876X.2015.1050282">Hernandez et al.</a>, 2015.</div>

---

<!-- _class: result -->

<div class="fig">

![](figures/comparisons.png)

<span class="caption"><b>Figure A.</b> Each day of a forecast is compared to the same day of the target: *first the reanalysis, then the observations*.</span>

</div>

---

# Experimental setup

The forecast and the reanalysis are produced by the same numerical model (NEMO-BAMHBI), on the same grid: they only differ in their *atmospheric forcing and assimilation*. All the experiments are performed on the period 2025–2026 (the forecasts available so far).

<style scoped>
.notation td:nth-child(3), .notation th:nth-child(3), .notation td:nth-child(5), .notation th:nth-child(5) { padding-left: 34px; }
</style>

<div class="notation" style="margin-top: 90px">

| Variable | Domain | Satellite | Days | In situ | Measurements |
|---|---|---|---|---|---|
| Sea surface height, wind stress | surface | height: L3, L4 | $632$ | – | – |
| Temperature, salinity | $59$ levels | L3, L4 | $632$ | floats ($15$), buoys and stations | $32\,160$; $23\,614$ |
| Currents | $59$ levels | – | – | – | – |
| Chlorophyll, oxygen | $59$ levels | chlorophyll: L3, L4 | $631$ | floats ($2$ BGC; $5$ with oxygen), buoys and stations | $4\,678$; $7\,713$ |
| Nitrate, phosphate, silicate, light | $59$ levels | – | – | – | – |

</div>

<div class="footnote">Days with satellite data, and in situ measurements as super-observations (daily means per platform, model cell and level). Atmospheric forcing: ERA5 for the reanalysis, ECMWF IFS forecasts for the forecast. Assimilation in the operational system: satellite chlorophyll every day, Argo oxygen when available (about once a week). Oxygen: broken sensors that keep a good quality flag removed.</div>

---

## Processing of the data

Every daily field is first **corrected**: negative values are set to zero and impossible values removed. To compare it with the observations, model and observations are put on a *common grid*, always the coarser of the two. For the satellite, the finer field is averaged over the cells of the coarser one: the model over a satellite pixel, or a 1 km satellite field over a model cell. For the in situ measurements, first averaged per day and model cell as **super-observations**, the model is interpolated bilinearly to their position and linearly to their depth.

<div class="footnote">The corrections come from a previous audit of the Neptune datasets. Credits: <a href="https://doi.org/10.1175/2007JTECHO558.1">Oke and Sakov</a>, 2008.</div>

---

<!-- _class: result -->

<div class="fig">

![](figures/processing.png)

<span class="caption"><b>Figure B.</b> The main steps, from the daily fields to the metrics, *for both targets*.</span>

</div>

---

<!-- _class: result -->

<div class="fig">

![](figures/domains.png)

<span class="caption"><b>Figure C.</b> The three regions over which *the error is averaged*.</span>

</div>

<div class="footnote">In a region, the squared error is averaged over the points of each level, then over the levels (each counting with its volume), before the square root.</div>

---

## Metrics

We compute these metrics for each of the $541$ runs, each variable, lead and region:

- **Errors**: bias, RMSE, unbiased RMSE, mean absolute error (the CRPS of a single forecast).
- **Structure**: spatial and anomaly correlations, ratio of standard deviations.
- **Skill**: against the persistence and the climatology; percent bias and Nash–Sutcliffe efficiency.
- **Hypoxia** on the shelf: hits and false alarms, recall, precision, F1, ETS, SEDI and ROC curves.

<div class="footnote">In this presentation we only show the RMSE: every diagnostic is computed and stored on Lucia.</div>

---

<!-- _class: result -->

# Diagnostics against the reanalysis

<div class="fig">

![](figures/region_votemper.png)

<span class="caption"><b>Figure D.</b> **Temperature**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->

<div class="fig">

![](figures/region_vosaline.png)

<span class="caption"><b>Figure E.</b> **Salinity**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->

<div class="fig">

![](figures/region_CHL.png)

<span class="caption"><b>Figure F.</b> **Chlorophyll**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->

<div class="fig">

![](figures/region_DOX.png)

<span class="caption"><b>Figure G.</b> **Oxygen**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->

# Diagnostics against the observations

<div class="fig">

![](figures/insitu.png)

<span class="caption"><b>Figure H.</b> Root mean square error where the target is the in situ observations, mean across runs (*standard deviation not shown*). Oxygen without the broken sensors.</span>

</div>

---

## Oxygen against the observations

Our first oxygen error against the observations, about $60$ mmol m$^{-3}$, was inflated by *broken sensors that keep a good quality flag*.

- **Broken sensors**: two Romanian moorings read almost zero at the surface from spring 2026, two thirds of the squared error. A filter of physical plausibility removes them, and only $3\%$ of the data.
- **A real error remains**: about $33$ mmol m$^{-3}$, a model error in the *oxycline* ($30$ to $100$ m), where oxygen falls from its surface value to zero.
- **Forecast against reanalysis**: in the oxycline, the reanalysis has too much oxygen (its oxycline is too deep), while the forecast has almost no bias.
- **Assimilation statistics** ($11.5$ mmol m$^{-3}$): one Argo profile a week, three quarters of its levels anoxic. A good check of the analysis, not a measure of the model.

---

<!-- _class: result -->

<div class="fig">

![](figures/oxygen_layers.png)

<span class="caption"><b>Figure I.</b> **Oxygen** against the in situ observations, by depth: root mean square error and bias over all leads of the $541$ runs. *The error sits in the oxycline*.</span>

</div>

---

<!-- _class: dark -->

## What's next

- Compute the same diagnostics for the emulator, on the same period, to overlay its curves on those of the forecast.

---

<!-- _paginate: false -->

<div class="appno">I</div>

# Appendix

Before interpreting the flat error of the forecast against the reanalysis, *independent agents re-checked* the code and the data:

- **Days**: each lead is compared to the right day of the reanalysis; the $11$ days of every run are distinct and complete.
- **Fields**: the error maps change from lead to lead, and the forecast follows the day-to-day changes of the reanalysis.
- **Another path**: against satellite SST, the forecast is also warmer than the reanalysis ($+2.0$ against $+0.6\,^\circ$C on 17 July 2025).
- **Verdict**: no bug; the gap at lead $0$ is real.

---

<!-- _paginate: false -->

<div class="appno">II</div>

## Potential explanations

Our hypothesis: the forecast was *never recalibrated on the reanalysis*, so their starting points are too far apart for the two to be comparable.

- **Continuous run**: lead $0$ of a run matches lead $1$ of the previous one (correlation $0.98$), Tuesdays included.
- **Seasonal offset**: at the surface, $68\%$ of the squared error is a basin-wide bias, from $-0.9$ to $+3\,^\circ$C, likely built by the two forcings.
- **Near saturation**: at lead $0$, the error already reaches $82\%$ of that of two unrelated fields.
- **Reanalysis as truth?** Against the observations, the forecast sometimes beats the reanalysis (salinity; oxygen, whose oxycline is too deep in the reanalysis).

Is this gap expected? And is the reanalysis a *reliable ground truth* for the emulator?

---

<!-- _paginate: false -->

<div class="appno">III</div>

## An offset between two systems

We break down the temperature error against the reanalysis by depth, at leads $0$ and $10$: it only *grows with the lead in the upper $20$ m*, and stays the same below.

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">IV</div>

<div class="fig">

![](figures/profile.png)

<span class="caption"><b>Figure J.</b> Temperature RMSE and bias against the reanalysis by depth: *the same at leads $0$ and $10$* below $20$ m.</span>

</div>

<div class="alert">

**Problem.** Against the reanalysis, the error is mostly a fixed offset, peaking near $17$ m.

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">V</div>

<div class="fig">

![](figures/surface_variables.png)

<span class="caption"><b>Figure K.</b> **Sea surface height and wind stress**: root mean square error where the target is the reanalysis, *mean and standard deviation* across runs.</span>

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">VI</div>

<div class="fig">

![](figures/region_uo.png)

<span class="caption"><b>Figure L.</b> **Zonal current**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">VII</div>

<div class="fig">

![](figures/region_vo.png)

<span class="caption"><b>Figure M.</b> **Meridional current**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">VIII</div>

<div class="fig">

![](figures/region_PAR.png)

<span class="caption"><b>Figure N.</b> **Light (PAR)**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">IX</div>

<div class="fig">

![](figures/region_NOS.png)

<span class="caption"><b>Figure O.</b> **Nitrate**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">X</div>

<div class="fig">

![](figures/region_PHO.png)

<span class="caption"><b>Figure P.</b> **Phosphate**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _class: result -->
<!-- _paginate: false -->

<div class="appno">XI</div>

<div class="fig">

![](figures/region_SIO.png)

<span class="caption"><b>Figure Q.</b> **Silicate**: root mean square error where the target is the reanalysis, *mean and standard deviation* across the $541$ runs.</span>

</div>

---

<!-- _paginate: false -->

<div class="appno">XII</div>

## Sources

- dawgz, scheduling of the jobs: [github.com/francois-rozet/dawgz](https://github.com/francois-rozet/dawgz)
- xarray and zarr, storage of the ingredients: [github.com/pydata/xarray](https://github.com/pydata/xarray)
- Copernicus Marine Toolbox, observations: [github.com/mercator-ocean/copernicus-marine-toolbox](https://github.com/mercator-ocean/copernicus-marine-toolbox)
- Vandenbulcke et al., [Quality information document BLKSEA_ANALYSISFORECAST_BGC_007_010](https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf), 2025
