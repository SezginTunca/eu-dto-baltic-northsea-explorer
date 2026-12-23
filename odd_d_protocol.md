# ODD+D Protocol: Baltic–North Sea Boundedly Rational Fleet Agent-Based Model

- **Live Interactive Map:** [EU DTO Social-Ecological What-If Explorer](https://sezgintunca.github.io/eu-dto-baltic-northsea-explorer/)
- **Diagnostic Figures:** [High-Resolution Diagnostic Figures Gallery](https://sezgintunca.github.io/eu-dto-baltic-northsea-explorer/figures.html)
- **Repository Overview:** [README.md](README.md)

Standardized documentation following Grimm et al. (2020) ODD and Müller et al. (2013) ODD+D guidelines for human decision-making in social-ecological systems (Baltic–North Sea Digital Twin Ocean pilot).

---

## I. Overview

### 1. Purpose and Patterns

The purpose of this model is to evaluate how spatial maritime planning scenarios (offshore wind expansion, strict 30×30 marine protected areas, and participatory multi-use co-location) reshape fishing-effort redistribution, habitat pressure, and small-scale coastal livelihoods across the Baltic Sea and North Sea. Rather than assuming smooth, globally optimal fleet reallocation, the model uses pattern-oriented modeling to reproduce four observed empirical patterns:

1. Spatial clustering and habitual fidelity of vessels around home ports and historic fishing grounds.
2. Boundary crowding ("fishing-the-line") immediately adjacent to offshore wind arrays and closed conservation zones.
3. Asymmetric displacement vulnerability between short-range small-scale coastal vessels (<12 m) and mobile demersal trawlers (≥12 m).
4. Localized benthic habitat degradation and recovery lag when displaced trawling concentrates in open planning units.

### 2. Entities, State Variables, and Scales

Standardized under the SESMAD social-ecological ontology (resource units, actor groups, governance systems, and biophysical/governance interactions):

- **Spatial units** (57 marine ICES Statistical Rectangles, clipped to 1:10m coastline; 5.5°E–19.5°E, 54.0°N–58.5°N): coordinates, marine area (km²), baseline sector exposures (offshore wind, demersal trawling, small-scale fishing, shipping, mariculture), empirical wind capacity (MW), marine protected area coverage (%), 12 NM coastal share (%), benthic habitat quality state $B_g(t) \in [0.15, 1.0]$, and closure-bordering indicator.
- **Home-port nodes** (120 commercial fishing ports): geographic coordinates anchoring fleet steaming distances.
- **Vessel agents** (240 discrete entities):
  - **Small-scale passive-gear vessels** (`n_ssf = 130`, <12 m length): home port $p(i)$, maximum steaming range $d_i^{\max} \in [55, 90]$ km, aspiration threshold $\tau_i$, habitual memory vector $H_{i,g}(t)$, operating reserve, distress streak counter, and active/exited viability flag.
  - **Mobile demersal trawlers** (`n_dt = 110`, ≥12 m length): home port $p(i)$, maximum steaming range $d_i^{\max} \in [220, 360]$ km, aspiration threshold $\tau_i$, habitual memory vector $H_{i,g}(t)$, and crowding sensitivity $\kappa_i$.
- **Governance / environment globals:** scenario closure multipliers (`wind_mult`, `mpa_share`, `co_location_bonus`), vessel access masks, and seasonal weather noise.
- **Temporal scale:** discrete seasonal time step (1 tick = 1 quarter / season), simulated over 24 ticks (6 years) with 40 Monte Carlo replications per scenario.

### 3. Process Overview and Scheduling

At each seasonal tick $t = 0, \dots, 23$, processes execute in the following synchronous schedule:

1. **Environmental forcing update:** draw seasonal weather factor per rectangle and compute effective catch revenue availability given current benthic quality $B_g(t)$ and governance access.
2. **Satisficing and ground-selection decision:** active vessel agents verify access and aspiration threshold $\tau_i$; agents failing either condition re-evaluate feasible open rectangles within steaming range via boundedly rational utility.
3. **Habitual memory update:** decay past site memory and reinforce the chosen rectangle.
4. **Effort aggregation and realized returns:** compute vessel counts, congestion-penalized returns, and fuel steaming costs.
5. **Peer-network information update:** share realized returns across each agent's 6 same-fleet peers (a circular index ring of offsets $`\{-3, -2, -1, +1, +2, +3\}`$ within each fleet collective).
6. **Biophysical state update:** update benthic habitat quality $B_g(t+1)$ balancing logistic recovery against demersal trawling intensity.
7. **Livelihood viability check:** update operating reserves of <12 m vessels and record forced exits after sustained economic distress.

---

## II. Design Concepts (ODD & ODD+D)

### 4.1 Basic Principles

Grounded in selective realism (linking gridded Digital Twin environmental layers to discrete human fleets), bounded rationality, erotetic satisficing, and Ostrom-style spatial governance rules.

### 4.2 Emergence

Boundary crowding ratios along wind and MPA edges, small-scale fisher viability and forced-exit rates, benthic recovery threshold exceedances, and adjusted cumulative impact scores emerge endogenously from micro-level agent choices rather than top-down quotas.

### 4.3 Adaptation

Agents adapt fishing locations when spatial closures restrict access, benthic depletion reduces catch returns, or congestion depresses net revenue below aspiration threshold $\tau_i$.

### 4.4 Objectives

Agents seek to maintain net economic return (revenue net of steaming fuel and congestion costs) at or above their heterogeneous aspiration threshold $\tau_i$ rather than pursuing global profit maximization.

### 4.5 Learning

Habitual memory $H_{i,g}(t)$ reinforces previously successful fishing grounds over time (exponential decay 0.86, reinforcement +0.35), representing experiential learning and site fidelity.

### 4.6 Prediction

Agents form short-horizon expectations using realized previous-season returns, current accessibility rules, and observed peer-network signals rather than perfect foresight of future benthic states.

### 4.7 Sensing

Agents perceive governance access in reachable rectangles, steaming distance from home port, cell congestion from the prior tick, and catch returns from 6 connected peers within their fleet segment.

### 4.8 Interaction

Direct interaction occurs through (a) peer-network information sharing of fishing-ground returns and (b) indirect spatial competition via vessel crowding penalties and shared benthic habitat depletion.

### 4.9 Stochasticity

Initial port assignments, steaming radii, behavioral weights ($\beta_1, \beta_2, \beta_3, \beta_4$), seasonal weather shocks ($`\mathcal{N}(1.0, 0.045^2)`$), and perceptual utility noise ($`\mathcal{N}(0, 0.12^2)`$) introduce controlled stochasticity managed by explicit random seeds.

### 4.10 Collectives

Two fleet collectives operate with distinct spatial footprints, governance access rules, and peer networks: small-scale coastal passive-gear fishers (<12 m) and mobile demersal trawlers (≥12 m). Social norms and institutional rules govern access inside co-located wind–mariculture buffers versus strict conservation closures.

### 4.11 Observation

Model observation records steady-state (final 8 ticks) mean effort densities in closure-bordering versus interior rectangles, <12 m vessel viability and forced-exit percentages, benthic state trajectories, threshold exceedance shares ($B_g \lt 0.72$), and baseline-normalized cumulative impact indices.

### ODD+D Human Decision-Making Summary

- **Individual decision making:** two-stage erotetic heuristic combining aspiration-threshold satisficing with boundedly rational discrete site choice under habit and social influence.
- **Heterogeneity:** vessel-level variation across fleet segment, home port, maximum steaming range, preference weights, and aspiration threshold.
- **Social norms and institutions:** peer-network imitation, formal exclusion from strict MPAs and wind turbine arrays, and multi-use co-location permissions for passive gear.

---

## III. Details

### 5. Initialization

The initial state (`seed = 2026`) loads 57 coastline-clipped ICES rectangles, 120 coastal ports, empirical baseline exposures, and sets initial benthic quality $B_g(0) = 1.0$ across all cells. Agents are assigned to home ports proportionally to reachable sea area, initialize habitual memory on their highest net-return reachable rectangle, and start with operating reserve 1.35.

### 6. Input Data

Static and semi-static forcing layers are supplied from the companion prototype data directory: coastline-clipped ICES rectangles, EMODnet offshore wind capacities, HELCOM and Natura 2000 MPA coverage, 12 NM territorial sea share, ICES VMS bottom-trawling exposure, mariculture site density, and 120 commercial fishing port coordinates. No external live network requests occur during simulation runs.

### 7. Submodels

#### 7.1 Boundedly Rational Utility Equation

Triggered when access < 0.45 or prior return < $\tau_i$:

$$
U_{i,g'}(t) = \beta_1 \widehat{R}_{i,g'}(t) - \beta_2 d_{p(i),g'} + \beta_3 H_{i,g'}(t) + \beta_4 I_{\mathcal{N}_i,g'}(t-1) - \kappa_i \frac{N_{g'}(t-1)}{\tilde{A}_{g'}}
$$

where $`\tilde{A}_{g'} = A_{g'} / \mathrm{median}(A)`$ is the median-normalized marine area of rectangle $g'$.

#### 7.2 Benthic Habitat State Update

$$
B_g(t+1) = \mathrm{clip}\left(B_g(t) + 0.072(1 - B_g(t)) - 0.0085 \max(0.55, m_{\text{trawl}}) \frac{N_{\text{DT},g}(t)}{\tilde{A}_g}, 0.15, 1.0\right)
$$

#### 7.3 Livelihood Viability Exit Rule

For <12 m vessels, using distress floor $`0.50 \tau_i`$ and the operating reserve update below, vessels exit permanently when the cumulative distress streak reaches 6 consecutive ticks or operating reserve drops to or below 0.10:

$$
R_i(t+1) = \mathrm{clip}\left(R_i(t) + 0.25(r_i(t) - 0.50 \tau_i), -1.0, 2.5\right)
$$

#### 7.4 Surrogate Emulation Submodel

320 stratified Latin Hypercube designs spanning 6 policy and behavioral parameters (`wind_mult`, `mpa_share`, `co_location_bonus`, `habit_weight`, `peer_imitation`, `aspiration_ratio`) train 5-fold cross-validated Gradient Boosting regressors predicting cumulative impact, small-scale viability, and boundary crowding in sub-millisecond query time for interactive workshops.

#### Core Parameter Table

| Parameter | Symbol | Value / Range | Role |
| :--- | :--- | :--- | :--- |
| Small-scale vessel count | `n_ssf` | 130 | Passive-gear coastal vessels (<12 m) |
| Demersal trawler count | `n_dt` | 110 | Mobile bottom-contact trawlers (≥12 m) |
| SSF steaming radius | $d_i^{\max}$ | 55–90 km | Home-port spatial constraint |
| DT steaming radius | $d_i^{\max}$ | 220–360 km | Mobile offshore operating radius |
| Habit memory decay / gain | — | 0.86 / +0.35 | Site fidelity reinforcement |
| Peer network degree | $`\lvert \mathcal{N}_i \rvert`$ | 6 | Same-fleet circular index-ring information sharing |
| Congestion sensitivity | $\kappa_i$ | 0.42 (SSF) / 0.30 (DT) | Crowding penalty |
| Benthic recovery / depletion | $\rho_{\text{ben}}, \delta_{\text{trawl}}$ | 0.072 / 0.0085 | Two-way habitat feedback |
| Benthic threshold | $B_{\text{crit}}$ | 0.72 | Recovery exceedance benchmark |
| Aspiration ratio | $\tau_i / \pi_i^0$ | 0.55–0.88 (default 0.72) | Satisficing switching trigger |
