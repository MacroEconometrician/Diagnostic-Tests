##  Project Overview

This project operationalises two of the most consequential violations of the Gauss-Markov assumptions in applied macro-econometrics:

| Violation | Consequence | Remedy Implemented |
|---|---|---|
| **Heteroskedasticity** | Biased standard errors → incorrect t-stats and significance | HC3 Robust SE · WLS |
| **Serial Correlation (Autocorrelation)** | Underestimated SE → spurious significance | HAC (Newey-West) Robust Covariance |

### Part A: Heteroskedasticity : Simulated Data

**Setup:** 500 synthetic observations with intentionally heteroskedastic errors — variance of the error term scales with |X|, directly violating the homoskedasticity assumption (Gauss-Markov Assumption 5).

```python
X = np.random.normal(0, 1, 500)
e = np.random.normal(0, np.abs(X), 500)   # Var(e|X) = |X| — not constant
Y = 2 + 1.5*X + e
```

**Key Result — Standard vs. Robust SE:**

| Estimator | Intercept SE | Slope SE |
|---|---|---|
| OLS (standard) | 0.0470 | 0.0480 |
| HC3 Robust | 0.0475 | **0.1073** |

The slope SE more than doubles under HC3 — OLS was severely underestimating uncertainty. The coefficient (`β ≈ 1.5`) remains unbiased, but OLS-based inference would have produced artificially narrow confidence intervals and inflated t-statistics.

**HC3** (Davidson-MacKinnon) is preferred over HC1/HC2 in small-to-medium samples because it applies a stronger leverage correction, making it more conservative and reliable.

---

### Part B: Heteroskedasticity : Applied Wage Data

**Setup:** 600 cross-sectional observations simulating wage determination. Variance of wages grows with education level — a realistic feature of labour markets (higher education → more dispersed earnings).

```python
wage = 15000 + 2000*education + 500*experience + N(0, 1500*education)
```

**Breusch-Pagan Test Result:**

```
Breusch-Pagan LM stat: 38.526
p-value: 0.0000
```

p < 0.05 → **Reject H₀ of homoskedasticity.** Heteroskedasticity is formally confirmed.

**SE Comparison (OLS vs. HC3 vs. WLS):**

| Variable | OLS SE | HC3 SE | WLS Coef |
|---|---|---|---|
| Constant | 3,614.8 | 3,357.9 | ✓ Adjusted |
| Education | 236.2 | 238.0 | ✓ Adjusted |
| Experience | 71.2 | 72.9 | ✓ Adjusted |

**Two-solution approach:**
- **Solution 1 — HC3 Robust SE:** Keeps OLS coefficients, corrects inference only. Preferred when the variance structure is unknown.
- **Solution 2 — WLS:** Re-weights observations by inverse of predicted variance. More efficient when the variance structure can be modelled, but requires correct specification of weights.

---

### Part C: Serial Correlation : Cross-Country Autocorrelation Scan (40 Countries) | Read Data

**Model:** `GDP_Growth = β₀ + β₁·CPI + β₂·Govt_Spending + ε`
**Data:** Annual panel, 2010–2025, N=16 per country.

**Tests:**
- **Durbin-Watson (DW):** DW ≈ 2 = no autocorrelation; DW < 2 = positive; DW > 2 = negative
- **Breusch-Godfrey (BG), nlags=2:** Lagrange Multiplier test; rejects H₀ of no autocorrelation at p < 0.05

**Summary of flagged countries (BG p < 0.05):**

| Country | N | R² | DW | BG LM | BG p-value |
|---|---|---|---|---|---|
| Austria | 16 | 0.272 | 2.329 | 9.937 | **0.0070** |
| Switzerland | 16 | 0.235 | 2.656 | 7.006 | **0.0301** |
| Belgium | 16 | 0.326 | 2.879 | 6.835 | **0.0328** |
| Kosovo | 16 | 0.284 | 2.934 | 6.725 | **0.0346** |
| Norway | 16 | 0.056 | 2.286 | 6.436 | **0.0400** |
| Luxembourg | 16 | 0.067 | 2.649 | 6.313 | **0.0426** |
| Latvia | 16 | 0.487 | 2.249 | 6.277 | **0.0433** |
| Poland | 16 | 0.157 | 2.435 | 6.141 | **0.0464** |

**8 of 40 countries (20%)** exhibit statistically significant serial correlation — all warrant HAC correction before publishing inference. The remaining 32 countries, including the UK, France, Germany, and Spain, show no significant autocorrelation.

Notable clean results: Romania (R²=0.671, DW=1.93), Cyprus (R²=0.501), Iceland (R²=0.498) — relatively high explanatory power with no autocorrelation concern.

---Tools
Python |R |Excel
