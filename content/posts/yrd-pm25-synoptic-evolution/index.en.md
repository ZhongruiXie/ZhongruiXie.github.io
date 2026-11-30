+++
date = '2026-07-04T00:01:00+08:00'
draft = false
title = 'Research Overview | Evolution of Dominant Synoptic Weather Patterns Associated with PM2.5 Pollution in the YRD'
author = 'Zhongrui Xie'
description = 'Synoptic classification (SOM) and Markov transition analysis of 1,441 PM2.5 pollution events across 41 cities in the Yangtze River Delta from 2015 to April 2025 (Atmospheric Research, 2026).'
tags = ['PM2.5', 'Synoptic Classification', 'SOM', 'Yangtze River Delta', 'Atmospheric Research']
categories = ['Research']

[cover]
  image = '/images/papers/yrd-pm25-2026/graphical-abstract.jpg'
  alt = 'Graphical Abstract: Evolution of dominant synoptic weather patterns associated with PM2.5 pollution events in the YRD'
  caption = 'Graphical Abstract. SOM synoptic classification and decadal evolution of 1,441 PM2.5 pollution events in the Yangtze River Delta.'
  relative = false
+++

<div class="paper-card">
  <div class="paper-venue">Atmospheric Research · Volume 342 (2026), 109205 · Available online 4 July 2026</div>
  <div class="paper-en-title">Evolution of dominant synoptic weather patterns associated with PM<sub>2.5</sub> pollution events in the Yangtze River Delta over the past decade</div>
  <div class="paper-authors">
    <strong>Zhongrui Xie</strong><sup>a</sup>, Lili Shi<sup>b</sup>, Xianman Ye<sup>b</sup>, Qifan Shuai<sup>b</sup>, Yaofu Zhu<sup>c</sup>, Xiyao Chen<sup>a,**</sup>, Ben Ye<sup>a</sup>, Liang Xu<sup>d</sup>, Min Gao<sup>a</sup>, Shupeng Zhu<sup>a</sup>, Shoujuan Shu<sup>a</sup>, Renguang Wu<sup>a</sup>, Weijun Li<sup>a,e,*</sup>
  </div>
  <div class="paper-affil">
    <sup>a</sup> Department of Atmospheric Sciences, School of Earth Sciences, Zhejiang University ·
    <sup>b</sup> Hangzhou Ecological Environment Monitoring Center ·
    <sup>c</sup> Hangzhou Meteorological Bureau ·
    <sup>d</sup> College of Sciences, China Jiliang University ·
    <sup>e</sup> Western Zhejiang Field Research Station for Mountainous Heavy Rain, CMA
  </div>
  <div class="paper-links">
    <a class="paper-btn paper-btn-primary" href="https://doi.org/10.1016/j.atmosres.2026.109205" target="_blank" rel="noopener">DOI / Full Text</a>
    <a class="paper-btn paper-btn-primary" href="/posts/yrd-pm25-synoptic-evolution/">中文版</a>
    <a class="paper-btn" href="#2-data-and-methodology">Data &amp; Methods</a>
    <a class="paper-btn" href="#3-key-findings">Key Results</a>
    <a class="paper-btn" href="#5-code-and-data-availability">Code &amp; Data</a>
    <a class="paper-btn" href="#6-citation">BibTeX</a>
  </div>
</div>

<div class="paper-metrics">
  <div class="paper-metric-item">
    <div class="paper-metric-value">1,441 Events</div>
    <div class="paper-metric-label">PM<sub>2.5</sub> pollution days across 41 YRD cities (2015–Apr 2025)</div>
  </div>
  <div class="paper-metric-item">
    <div class="paper-metric-value">−18 days/yr</div>
    <div class="paper-metric-label">Overall declining rate of regional pollution frequency</div>
  </div>
  <div class="paper-metric-item">
    <div class="paper-metric-value">−8.6 days/yr</div>
    <div class="paper-metric-label">Rapid decline in spring–summer PM<sub>2.5</sub>–O<sub>3</sub> events (P3)</div>
  </div>
  <div class="paper-metric-item">
    <div class="paper-metric-value">68% Variance</div>
    <div class="paper-metric-label">Six dominant synoptic regimes (P1–P6) via 2×3 SOM</div>
  </div>
</div>

## Highlights

1. Six dominant synoptic weather patterns (P1–P6) were objectively identified from 1,441 PM<sub>2.5</sub> pollution events across 41 Yangtze River Delta (YRD) cities (Jan 2015 – Apr 2025) using a Self-Organizing Map (SOM) neural network.
2. Regional pollution frequency declined at an average rate of **18 days/year**, with spring–summer PM<sub>2.5</sub>–O<sub>3</sub> compound pollution events (P3) exhibiting the steepest decline at **8.6 days/year**.
3. Cold-front and Asian dust-influenced events (P6) showed no statistically significant downward trend over the past decade while producing the broadest spatial coverage and highest population-weighted exposure.
4. Autumn–winter pollution regimes share coherent meteorological evolution, with pollution peaks consistently coinciding with the shallowest planetary boundary layer height (PBLH).
5. First-order Markov chain analysis quantifies distinct persistence and interconversion pathways among synoptic regimes, offering a physical basis for regime-oriented regional joint control and early warning.

---

## 1. Background and Motivation

Although China's Clean Air Action has driven a substantial nationwide reduction in ambient PM<sub>2.5</sub> concentrations over the past decade, air pollution episodes remain strongly modulated by large-scale atmospheric circulation and local boundary-layer meteorology. In the Yangtze River Delta (YRD)—comprising Shanghai, Jiangsu, Zhejiang, and Anhui with dense population and intensive economic activity—regional haze events continue to occur frequently under unfavorable synoptic configurations.

Previous meteorological investigations have largely relied on single-station statistical correlations or single-point backward trajectory analyses (such as HYSPLIT and PSCF), which cannot fully capture the coordinated regional-scale circulation controls governing multi-city pollution episodes. Linear clustering techniques (e.g., T-PCA, EOF, K-means) also face limitations when resolving nonlinear atmospheric circulation structures. To address these gaps, this study adopts a regional perspective combining nonlinear SOM synoptic classification, population-weighted exposure assessment, composite meteorological profiling, and Markov transition dynamics to elucidate the decadal evolution of pollution-related synoptic regimes in the YRD.

---

## 2. Data and Methodology

Daily observations of PM<sub>2.5</sub> (along with auxiliary PM<sub>10</sub> and O<sub>3</sub>) from 41 prefecture-level cities in the YRD were obtained from the China National Environmental Monitoring Centre (CNEMC) for January 2015 through April 2025. Following China's Ambient Air Quality Standards (GB 3095–2012), a regional pollution day was defined whenever daily mean PM<sub>2.5</sub> exceeded 75 μg/m<sup>3</sup> in at least one of the 41 cities, yielding **1,441 pollution events**. Corresponding meteorological fields were drawn from ECMWF ERA5 reanalysis (0.25° × 0.25°), including 850 hPa geopotential height and wind, sea-level pressure (SLP), 2 m air temperature, and planetary boundary layer height (PBLH).

The analytical framework integrates four components. First, daily 08:00 UTC 850 hPa geopotential height fields over 26–41°N, 106–123°E were classified using the `MiniSom` Python implementation of the Self-Organizing Map; after evaluating 2×2 (58% explained variance) and 3×3 (72%) lattices, a **2×3 topology (six nodes, ~68% explained variance)** was selected to balance pattern discrimination and sample representativeness. Second, city- and province-level population-weighted exposure (PWE) to PM<sub>2.5</sub> was computed using resident population statistics from the National Bureau of Statistics of China. Third, composite 10-day meteorological evolutions (Day −5 to Day +5 relative to Day 0) were constructed for PM<sub>2.5</sub>, 2 m temperature, and PBLH. Fourth, designating clean days as state P0, a 7×7 first-order Markov transition probability matrix (TPM) was constructed and tested at 90% and 95% confidence levels following Wilks (2019).

---

## 3. Key Findings

### 3.1 Spatiotemporal Variability and Decadal Trends

Over the past decade, YRD PM<sub>2.5</sub> pollution displayed a pronounced northwest-to-southeast decreasing gradient, with annual mean concentrations exceeding 45 μg/m<sup>3</sup> and annual exceedance days exceeding 40 days concentrated in northern Anhui and northern-central Jiangsu, whereas Shanghai and most of Zhejiang experienced substantially lower burdens. Intercity disparity in annual exceedance days reached **70.8 days** (over two months). All 41 cities exhibited downward trends, averaging **−2.6 μg/(m<sup>3</sup>·yr)** in annual mean concentration and **−6.3 days/yr** in exceedance days (steepest in Hefei at −10.4 days/yr, p < 0.001; smallest in Zhoushan, Huangshan, and Wenzhou at −1.0, −1.4, and −1.8 days/yr).

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig1.jpg" alt="Fig. 1 Spatial distribution and trends of PM2.5 pollution in the YRD" loading="lazy">
  <figcaption><strong>Fig. 1.</strong> Spatial distribution and linear trends of PM<sub>2.5</sub> pollution across 41 YRD cities over the past decade: (a) annual mean PM<sub>2.5</sub> concentration (μg/m<sup>3</sup>); (b) annual mean polluted days (&gt;75 μg/m<sup>3</sup>); (c) concentration trend; (d) polluted-day trend.</figcaption>
</figure>

Region-wide pollution frequency declined at approximately **18 days/year** since 2015, with more than **70%** of events concentrated in autumn and winter (October–February) and the lowest frequency in summer (June–August). Across all 1,441 pollution days, **63% (914/1,441)** affected more than five cities simultaneously. Under the tightened GB 3095–2026 standard (60 μg/m<sup>3</sup>, tightening further to 50 μg/m<sup>3</sup> by 2031), multi-city episodes affecting more than five cities would represent **96.3% (1,389/1,441)** of historical pollution days, underscoring the fundamentally regional nature of YRD haze.

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig2.jpg" alt="Fig. 2 Annual and monthly frequency and percentage of P1-P6" loading="lazy">
  <figcaption><strong>Fig. 2.</strong> Frequency and relative contribution of the six synoptic pollution weather types (P1–P6) in the YRD since 2015: (a) annual frequency; (b) annual percentage; (c) monthly frequency; (d) monthly percentage.</figcaption>
</figure>

---

### 3.2 Six Dominant Synoptic Weather Patterns (P1–P6)

Composite anomalies of 850 hPa geopotential height (Fig. 3) and sea-level pressure (Fig. 4) reveal distinct circulation structures and seasonal roles across P1–P6. During peak winter (November–February), **P1 (ridge-dominated high pressure)**, **P2 (weak trough control)**, and **P5 (strong northern high pressure)** together account for over 80% of pollution events. During May–August, **P3 (deep trough with warm, moist southwesterly flow)** dominates (>60% of events), driving spring–summer PM<sub>2.5</sub>–O<sub>3</sub> compound pollution. **P4** represents zonal westerly transport, while **P6 (southwestern high pressure with strong northwesterly flow)** corresponds to cold-front intrusion and transboundary dust–haze episodes.

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig3.jpg" alt="Fig. 3 Composite anomalies of 850 hPa Z and wind for P1-P6" loading="lazy">
  <figcaption><strong>Fig. 3.</strong> Composite anomalies of 850 hPa geopotential height (shading, gpm) and raw composite wind fields (vectors, m/s) for P1–P6. Green stippling and displayed wind vectors are statistically significant at the 95% confidence level.</figcaption>
</figure>

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig4.jpg" alt="Fig. 4 Composite anomalies of SLP and 2m wind for P1-P6" loading="lazy">
  <figcaption><strong>Fig. 4.</strong> Composite anomalies of sea-level pressure (shading, hPa) and raw composite 2 m wind fields (vectors, m/s) for P1–P6. Green stippling and wind vectors denote significance at the 95% confidence level.</figcaption>
</figure>

Accompanying the overall decline in pollution days, the relative composition of synoptic regimes underwent a clear structural shift (Table 1). **P3** declined most rapidly (**−8.6 days/yr**, p = 0.0011; relative share −3%/yr), reflecting the substantial weakening of traditional summertime secondary-aerosol compound pollution under emission controls. **P2** declined more slowly (−2.2 days/yr) while its relative share rose (+1%/yr). By contrast, neither **P5** (−0.9 days/yr, p = 0.33) nor **P6** (−1.2 days/yr, p = 0.12) exhibited a statistically significant downward trend.

| Pattern | Dominant Circulation &amp; Seasonality | Frequency Trend (days/yr) | Significance | Polluted Cities Mean (IQR / Median) | YRD PWE Mean (μg/m<sup>3</sup>) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **P1** | Ridge-dominated high pressure, weak winds (autumn–winter) | −3.1 | p = 0.0218 | 12.0 (3–20 / 8) | 63.1 |
| **P2** | Weak trough, wind shear &amp; inversions (autumn–winter, share +1%/yr) | −2.2 | p = 0.0012 | 12.6 (3–21 / 8) | 63.7 |
| **P3** | Deep trough, warm/moist southwesterlies, PM<sub>2.5</sub>–O<sub>3</sub> (spring–summer, share −3%/yr) | **−8.6** | p = 0.0011 | 6.6 (1–9 / 4) | 52.0 |
| **P4** | Zonal westerly transport (winter–spring transition) | −2.1 | p = 0.0069 | 12.8 (3–20 / 9) | 56.0 |
| **P5** | Strong northern high pressure, northerly transport (winter) | −0.9 | p = 0.33 | 10.0 (2–15 / 7) | 65.8 |
| **P6** | Southwestern high pressure, strong northwesterlies, cold-wave–dust–haze | −1.2 | p = 0.12 | **14.7 (4–39 / 12)** | **69.7** |

---

### 3.3 Spatial Footprint and Population-Weighted Exposure

Regional population-weighted PM<sub>2.5</sub> exposure follows the ranking **P3 (52.0) < P4 (56.0) < P1 (63.1) < P2 (63.7) < P5 (65.8) < P6 (69.7 μg/m<sup>3</sup>)**. Although P6 is not the most frequent regime, it exhibits the broadest spatial footprint (mean 14.7 cities, median 12, IQR 4–39) and widespread, spatially uniform positive PM<sub>2.5</sub> anomalies accompanied by elevated PM<sub>10</sub> anomalies, pointing to long-range Asian dust transport superimposed on regional haze. Under P6, even typically cleaner Zhejiang and Shanghai experience elevated PWE of 58.2 and 60.5 μg/m<sup>3</sup>, respectively. Provincially, Anhui generally exceeds Jiangsu in PWE, except under P5 where northeasterly convergence elevates upwind Jiangsu (73 μg/m<sup>3</sup>) slightly above Anhui (72 μg/m<sup>3</sup>).

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig5.jpg" alt="Fig. 5 Box-and-whisker plots of polluted city counts under P1-P6" loading="lazy">
  <figcaption><strong>Fig. 5.</strong> Distribution of the number of YRD cities experiencing daily PM<sub>2.5</sub> &gt; 75 μg/m<sup>3</sup> under each synoptic pattern (P1–P6). Horizontal lines denote medians and internal dots indicate means.</figcaption>
</figure>

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig6.jpg" alt="Fig. 6 Spatial distribution of PM2.5 anomalies under P1-P6" loading="lazy">
  <figcaption><strong>Fig. 6.</strong> Spatial distribution of PM<sub>2.5</sub> concentration anomalies (deviations from each city's 2015–2024 mean) across the YRD under P1–P6.</figcaption>
</figure>

---

### 3.4 Meteorological Evolution and Markov Transition Dynamics

The 10-day composite profiles (Day −5 to Day +5, Fig. 7) differentiate three physical evolution regimes. First, the autumn–winter patterns (**P1, P2, P4, P5**) show nearly invariant temperatures (within ±1 °C) and progressive PBLH compression reaching a minimum at the pollution peak before recovering after Day +1, allowing them to be grouped operationally as stagnant accumulation regimes. Second, **P3** maintains high temperatures (16–18 °C, peaking on Day 0) and a deeper boundary layer, consistent with warm, moist advection and enhanced photochemical oxidation. Third, **P6** maintains the highest multi-city PM<sub>2.5</sub> throughout the 10-day window, with temperature dropping from Day −5 to a minimum of 4–6 °C on Day +1 and PBLH remaining suppressed through Day +1 to Day +2, sustaining elevated PM<sub>2.5</sub> for approximately **four consecutive days (Day 0 to Day +3)**.

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig7.jpg" alt="Fig. 7 Evolution of PM2.5, 2m temperature, and PBLH from Day -5 to Day +5" loading="lazy">
  <figcaption><strong>Fig. 7.</strong> Composite evolution from 5 days before to 5 days after pollution events (Day −5 to Day +5) under P1–P6: (a) PM<sub>2.5</sub> concentration; (b) 2 m air temperature; (c) planetary boundary layer height (PBLH).</figcaption>
</figure>

The first-order Markov transition probability matrix (Fig. 8) demonstrates strong synoptic inertia: once a pollution regime is established, the next-day probability of clearing directly to a non-polluted day (P0) is only **12.6%–32.5%**. Self-persistence probabilities rank as **P3 (52.3%) > P5 (44.8%) > P1 (34.1%) > P6 (29.9%) > P2 (28.6%) > P4 (26.5%)**. Notable interconversion pathways include **P6 → P1 (24.1%)** and **P6 → P5 (18.2%)** following cold-front passage, as well as frequent transitions among autumn–winter haze regimes (**P2 → P1** at 27.6%, **P4 → P2** at 25.4%, and **P1 → P2** at 17.5%).

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig8.jpg" alt="Fig. 8 Transition probability matrix of pollution weather types" loading="lazy">
  <figcaption><strong>Fig. 8.</strong> First-order Markov transition probability matrix (%) between clean days (P0) and pollution weather types (P1–P6). Asterisks denote statistical significance (* 90%, ** 95% confidence level).</figcaption>
</figure>

---

## 4. Conclusions and Policy Implications

Synthesizing a decade of high-density surface observations and ERA5 reanalysis over the YRD, this study reveals a structural transition in pollution-related synoptic meteorology. While clean air actions have markedly curtailed spring–summer PM<sub>2.5</sub>–O<sub>3</sub> compound episodes (P3), autumn–winter stagnant regimes (P1, P2, P5) continue to dominate annual haze occurrence, and cold-wave–dust–haze events (P6) show no significant decline while causing the widest spatial impact, highest population exposure, and multi-day persistence.

Looking ahead toward stricter air quality standards (GB 3095–2026), regional air quality management in the YRD should transition from administrative-boundary controls toward **synoptic-regime-based joint prevention and early warning**. Operational early warning systems can integrate regime-specific triggers—such as persistent autumn–winter stagnation exceeding 2–3 consecutive days and upstream dust-related PM<sub>10</sub> anomalies—to enable timelier, more targeted emission interventions and public health protection.

---

## 5. Code and Data Availability

- **Observational &amp; Reanalysis Data**: Daily air quality observations were obtained from the China National Environmental Monitoring Centre (CNEMC), meteorological fields from ECMWF ERA5, and resident population data from the National Bureau of Statistics of China. Compiled datasets supporting this study are available upon reasonable request from the corresponding author (`12138042@zju.edu.cn`).
- **Analysis &amp; Visualization Scripts**: Processing and visualization scripts (SOM classification via `MiniSom`, ERA5 composite &amp; significance testing, PWE calculation, and Markov chain analysis) are currently being organized for archival and will be linked here once published on GitHub.

---

## 6. Citation

> Xie, Z., Shi, L., Ye, X., Shuai, Q., Zhu, Y., Chen, X., Ye, B., Xu, L., Gao, M., Zhu, S., Shu, S., Wu, R., & Li, W. (2026). Evolution of dominant synoptic weather patterns associated with PM<sub>2.5</sub> pollution events in the Yangtze River Delta over the past decade. *Atmospheric Research*, 342, 109205. https://doi.org/10.1016/j.atmosres.2026.109205

<div class="paper-cite">
<details>
<summary>Show BibTeX</summary>

```bibtex
@article{Xie2026YRD,
  title   = {Evolution of dominant synoptic weather patterns associated with PM2.5 pollution events in the Yangtze River Delta over the past decade},
  author  = {Xie, Zhongrui and Shi, Lili and Ye, Xianman and Shuai, Qifan and Zhu, Yaofu and Chen, Xiyao and Ye, Ben and Xu, Liang and Gao, Min and Zhu, Shupeng and Shu, Shoujuan and Wu, Renguang and Li, Weijun},
  journal = {Atmospheric Research},
  volume  = {342},
  pages   = {109205},
  year    = {2026},
  issn    = {0169-8095},
  doi     = {10.1016/j.atmosres.2026.109205},
  url     = {https://doi.org/10.1016/j.atmosres.2026.109205}
}
```

</details>
</div>

<div class="paper-ai-note">
  Note: This research overview page was generated and formatted with the assistance of AI (<strong>Antigravity, powered by Gemini 4</strong>) based on the published manuscript.
</div>
