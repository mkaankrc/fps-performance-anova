# Statistical Analysis of Crosshair Type, Player Skill, and Warm-Up Effects on FPS Performance

This repository presents a statistical experimental design study examining whether in-game crosshair settings, individual player differences, and short-term warm-up rounds significantly affect shooting performance in First-Person Shooter (FPS) games.

Prepared for **IST367 – Statistical Methods II** at **Hacettepe University, Department of Statistics**.

---

## Overview

A common belief among competitive FPS players is that tweaking in-game settings such as crosshair style directly improves aim performance. This study evaluates that claim using controlled experimental data collected in **AimLabs (Headshot mode)** and analyzed in **IBM SPSS Statistics** ($\alpha = 0.05$).

### Experimental Design
- **Dependent Variable:** Score (continuous)
- **Factors Analyzed:**
  - **Player:** 4 levels (`P1`, `P2`, `P3`, `P4`)
  - **Crosshair Type:** 2 levels (`Plus`, `Dot`)
  - **Round (Repeated Measure):** 3 consecutive rounds (`R1`, `R2`, `R3`)
- **Sample Size:** $N = 48$ observations (collected across 2 days; the `Day` variable was excluded from the final statistical models)

---

## Methodology & Key Findings

### 1. Assumption Checks
- **Normality (Shapiro-Wilk Test, per player group):** All $p > 0.05$ (no statistically significant deviation from normality observed across player groups).
- **Homogeneity of Variances (Levene's Test, by player group):** $p = 0.027 < 0.05$ (variance homogeneity violated; **HC3 robust standard errors** were reported alongside the Two-Way ANOVA).

### 2. Factorial Design: Player × Crosshair (Two-Way ANOVA & HC3)
| Effect | Test / Source | Statistic | p-value | Partial $\eta^2$ | Result |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Player Main Effect** | Type III ANOVA | $F = 15.569$ | $< 0.001$ | $0.539$ | Statistically Significant |
| **Crosshair Main Effect** | Type III ANOVA | $F = 3.128$ | $0.085$ | $0.073$ | Not Significant |
| **Player × Crosshair** | Type III ANOVA | $F = 0.083$ | $0.969$ | $0.006$ | Not Significant |
| **Crosshair (Ref. Player 4)** | HC3 Robust Estimates | $t = -0.967$ | $0.340$ | $0.023$ | Not Significant |

- Changing between **Plus** and **Dot** crosshairs showed no statistically significant main effect or player-specific interaction effect.
- Individual differences between players accounted for the largest share of score variance.

### 3. Repeated Measures ANOVA: Warm-Up Effect (Rounds 1–3)
- **Mauchly's Test of Sphericity:** $W = 0.693$, $p = 0.077 > 0.05$ (sphericity assumed).
- **Within-Subjects Effect (Round):** $F(2, 30) = 8.077$, **$p = 0.002$**, Partial $\eta^2 = 0.350$.
- Scores differed significantly across consecutive rounds, with the estimated marginal means profile plot showing a clear upward trend from Round 1 to Round 3.

---

## Limitations
- The `Day` variable from the data collection process was not included in the fitted models.
- Observations were collected from a limited sample of 4 players.
- Because repeated measurements originate from the same 4 participants across experimental conditions, observation dependency should be considered when interpreting the results.

---

## Full Report
The complete Turkish academic report—including full SPSS output tables, hypothesis tests, and profile plots—is available here:
- [IST367_DonemOdevi.pdf](./IST367_DonemOdevi.pdf)

> **Note:** Analyses were performed using **IBM SPSS Statistics**. The raw dataset is archived and not included in this repository.

---

## Author
**Muzaffer Kaan Karcı**  
Department of Statistics, Hacettepe University
