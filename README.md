# EU DTO Social-Ecological What-If Explorer (Baltic–North Sea Pilot)

Interactive spatial decision-support output, publication-grade diagnostic figures, and standardized ODD+D behavioral documentation for a 57-cell Baltic Sea and North Sea Digital Twin Ocean pilot.

- Live Interactive Map & Live Surrogate Explorer: https://sezgintunca.github.io/eu-dto-baltic-northsea-explorer/
- High-Resolution Diagnostic Figures Gallery: https://sezgintunca.github.io/eu-dto-baltic-northsea-explorer/figures.html
- Standardized Model Protocol: [odd_d_protocol.md](odd_d_protocol.md) (`17/17` CoMSES ODD, `3/3` ODD+D human-decision extensions)

Author: Dr. Sezgin Tunca, Ph.D. ([ORCID 0000-0001-6840-1466](https://orcid.org/0000-0001-6840-1466))

---

## Core Pilot Results

### 1. Static Baseline-100 Benchmark & Three-Dimensional Blue Justice
Cross-verified across Python, R, and browser JavaScript (`<= 0.01` tolerance) over 57 coastline-clipped ICES Statistical Rectangles (`400` Monte Carlo draws for 90% CIs).

| Scenario | Mean CIA Index (Baseline = 100) | Ecological Integrity | Ecosystem Services | Spatial Justice J(s) |
| :--- | ---: | ---: | ---: | ---: |
| Baseline Reference | 100.00 | 100.00 | 100.00 | 1.00 |
| Strict 30×30 MPA Closure | 72.15 | 127.19 | 114.95 | 0.55 |
| Uncoordinated Wind Expansion | 121.89 | 83.58 | 90.97 | 0.57 |
| Participatory Multi-Use Co-Location | 93.68 | 109.64 | 112.86 | 0.72 |

Three-way causal ablations show that omitting SEANERGY co-location weights raises participatory multi-use cumulative impact from `93.68` to `100.15` (`-6.47 pts` synergy relief), while omitting endogenous fleet displacement masks up to `+7.92%` local bottom-trawling spillover under uncoordinated wind expansion.

### 2. ODD+D Boundedly Rational Fleet ABM & Live Surrogate Screening
`240` port-anchored vessel agents (`130` `<12 m` passive-gear SSF, `110` `>=12 m` demersal trawlers) across `120` real commercial ports and `T = 24` seasonal ticks (`40` Monte Carlo replications per scenario; full specification in [odd_d_protocol.md](odd_d_protocol.md)).

| Scenario | ABM CIA Index | Edge Crowding | `<12 m` SSF Viability | Forced Exit | Benthic `<0.72` | Mean Benthic State |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline | 100.00 | 1.46× | 99.85% | 0.15% | 33.11% | 0.79 |
| Strict 30×30 MPA | 66.91 | 12.82× | 32.73% | 67.27% | 19.87% | 0.84 |
| Uncoordinated Wind | 115.79 | 2.71× | 32.42% | 67.58% | 37.85% | 0.75 |
| Participatory Multi-Use | 86.15 | 3.68× | 99.96% | 0.04% | 14.12% | 0.87 |

A 5-fold cross-validated Gradient Boosting surrogate emulator (`N = 320` 6D Latin Hypercube designs) accelerates workshop queries `743×` (`147.1 ms` → `0.20 ms`) with `R²_CV5 = 0.967` (CIA), `0.899` (`<12 m` SSF viability), and `0.663` (discontinuous edge crowding).

---

## Diagnostic Plates

![Empirical Baltic-North Sea Spatial Atlas](figures/fig_p1_empirical_baltic_northsea_atlas.png)
![Causal Ablations and Sub-Basin Spillover](figures/fig_p2_causal_ablation_and_subbasin_spillover.png)
![Pareto Frontier and Sobol Sensitivity](figures/fig_p3_pareto_frontier_and_sobol_sensitivity.png)
![Sub-Basin Relief Verification](figures/fig_r_subbasin_relief.png)

---

## Scope & Availability Note
This public repository hosts **core interactive outputs, diagnostic figures, and the ODD+D documentation protocol** for reviewer inspection. Underlying Python, R, Shiny, and QGIS scripts together with harmonized spatial input datasets are intentionally withheld at this stage and will be deposited as open FAIR archives upon peer-reviewed publication.
