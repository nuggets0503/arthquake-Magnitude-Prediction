# 🌍 Earthquake Magnitude Drivers (A Robust Regression Analysis)

> *A robust regression analysis to identify the geological and temporal drivers of earthquake magnitude in the Red Sea region, built to shift disaster planning from reactive to proactive.*

## 📌 Executive Summary
This project quantifies **what actually drives earthquake magnitude** in the Egypt–Red Sea region using 70 years of seismic records (1955–2024). Rather than predicting *when* an earthquake will strike, it isolates the measurable factors most associated with *how strong* one is — giving disaster planners a data-backed basis to prioritize monitoring and infrastructure investment.

To keep the findings trustworthy on messy, outlier-heavy seismic data, the analysis uses **robust regression (Hampel M-estimator)** rather than ordinary least squares, and validates every modeling assumption explicitly.

---

## 🎯 Business Problem
Disaster response is often reactive — resources move *after* a major event. The objective here is to identify the statistically significant drivers of earthquake magnitude so that monitoring and structural reinforcement can be targeted **before** events occur, shifting the region from reactive response to proactive preparedness.

---

## 🧪 Methodology
A disciplined regression workflow, with each assumption checked rather than assumed:
1. **Feature selection** — dropped latitude/longitude in favor of `distance_from_cairo_km` to avoid redundancy.
2. **Multicollinearity check** — Variance Inflation Factor (VIF) on all predictors.
3. **Assumption testing** — linearity (pair plots), Spearman rank correlation, residual normality (Q-Q plot), and homoscedasticity (residual-vs-fitted plot).
4. **Standardization** — all predictors scaled so coefficients are directly comparable in effect size.
5. **Robust modeling** — Hampel-norm robust linear regression to prevent extreme seismic outliers from distorting the fit.

---

## 📊 Key Findings
Four statistically significant drivers of magnitude were identified (p < 0.05):

| Driver | Interpretation |
| :--- | :--- |
| **RMS of seismic waves** (strongest, β ≈ 0.36) | Higher root-mean-square signals larger, more complex ruptures. |
| **90-day rolling average magnitude** | Elevated recent activity signals tectonic stress buildup. |
| **Depth** | Contributes significantly to magnitude variation. |
| **Year** | Controls for temporal shifts across the 70-year record. |

**Distance from Cairo was *not* significant** (p = 0.064) — proximity to the capital does not itself drive magnitude, though it remains relevant for exposure and risk.

---

## 💡 Recommendation
Prioritize investment in real-time seismic monitoring, since the 90-day rolling average magnitude is one of the strongest predictors and signals tectonic stress buildup ahead of major events. Reinforce infrastructure in high-exposure zones near key population centers, and treat rising short-term seismic activity as a trigger for heightened readiness — enabling a shift from reactive disaster response to proactive preparedness.

---

## 🛠️ Tech Stack
* **Python** — pandas, NumPy, statsmodels, scikit-learn, SciPy, seaborn, matplotlib
* **Environment:** Jupyter Notebook

## 📊 Data
**Source:** [Egypt–Red Sea Earthquake Dataset (1955–2024) on Kaggle](https://www.kaggle.com/datasets/ahmeduzaki/egypt-redsea-earthquake-dataset-1955-2024)
473 seismic events with location, depth, magnitude, and engineered temporal features. See `DATA.md` for the full data dictionary.

## 💻 Run Locally
```bash
git clone https://github.com/nuggets0503/earthquake-magnitude-prediction.git
cd earthquake-magnitude-prediction
pip install -r requirements.txt
jupyter notebook earthquake_magnitude_regression.ipynb
```

## ⚖️ License
GNU General Public License v3.0 — see the LICENSE file.
