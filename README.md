# AUDPC for Foliar Diseases

A browser-based AUDPC calculator for foliar diseases, with a worked example on northern leaf blight (NLB) in maize.

## ▶ [Open the AUDPC calculator](https://meer-sa.github.io/audpc-foliar-diseases/)

> The example dataset is **simulated** for method demonstration. It does not represent field trial results.

![AUDPC of NLB by treatment](audpc_chart.png)

## Results (simulated example)
| Treatment | AUDPC (%-days, mean ± SD) | sAUDPC (%) | Reduction vs control (%) |
|---|---|---|---|
| Untreated control | 938.7 ± 41.7 | 33.5 | 0.0 |
| Fungicide A | 533.7 ± 51.4 | 19.1 | 43.1 |
| Fungicide B | 383.0 ± 39.1 | 13.7 | 59.2 |
| Fungicide C | 312.7 ± 45.7 | 11.2 | 66.7 |

One-way ANOVA: F(3, 8) = 117.65, p < 0.001. All pairs differ significantly (Tukey's HSD, alpha = 0.05) **except Fungicide B vs C** (p = 0.29). This assumes a completely randomised design; a blocked trial needs a block term.

## Design of the example
4 treatments × 3 replicates × 10 tagged plants × 5 assessments (days 0, 7, 14, 21, 28) = 600 observations. Fungicide labels do not refer to any product or dose.

## Method
- Severity (%) = symptomatic leaf area / assessed leaf area × 100, averaged per plot
- AUDPC = Σ ((y_i + y_(i+1)) / 2) × (t_(i+1) − t_i), in %-days
- sAUDPC = AUDPC / (t_n − t_1)

## Use
- **Calculator:** open it [online](https://meer-sa.github.io/audpc-foliar-diseases/), or open `index.html` locally. One plot or replicate per calculation.
- **Excel:** `NLB_AUDPC_Example_Data.xlsx` (live formulas).
- **Python:** `pip install -r requirements.txt`, then `python audpc_analysis.py`.

## Limitations
Compare AUDPC values only for the same crop, disease, scoring method and period. AUDPC does not diagnose the cause, set a spray threshold or estimate yield loss.

## References
- Campbell, C. L., & Madden, L. V. (1990). *Introduction to Plant Disease Epidemiology*. Wiley.
- Simko, I., & Piepho, H.-P. (2012). The area under the disease progress stairs: Calculation, advantage, and application. *Phytopathology*, 102(4), 381–389. https://doi.org/10.1094/PHYTO-07-11-0216
