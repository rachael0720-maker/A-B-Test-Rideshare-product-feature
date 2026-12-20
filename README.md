# E-Commerce & Ride-Hailing A/B Test & City Operations Analysis

This project presents a statistical analysis of an A/B test comparing **Control** vs. **Experiment** groups alongside city-level hourly operational metrics using Python.

## Datasets
1. **`test.xlsx`** — A/B test data comparing **Control** vs. **Experiment** groups across 29 days (`2019-01-01` to `2019-01-29`).
2. **`city.xlsx`** — City-level hourly operational metrics across 30 days (`2013-09-01` to `2013-09-30`, hours `11`, `12`, `13`).

## Methodology
- **Data Cleaning & Validation:** Verified dataset shapes, missing values, date ranges, and group balance.
- **Metrics Defined:**
  - `conversion_rate` = `trips / requests`
  - `cancel_rate` = `canceled requests / requests`
  - `gmv_per_trip` = `gmv / trips`
  - `gmv_per_request` = `gmv / requests`
- **Hypothesis Testing (α = 0.05):**
  - **Two-Proportion Z-Test** for aggregate conversion rate and cancellation rate.
  - **Welch's Two-Sample t-Test** (`equal_var=False`) for daily average metrics (`requests`, `trips`, `gmv`, `coupon per trip`, `canceled requests`, `conversion_rate`, `cancel_rate`, `gmv_per_trip`, and `gmv_per_request`).
- **Visualization:** Line plots, boxplots, and scatter plots comparing Control vs. Experiment trends, plus city ETA error (`aETA - pETA`) and hourly conversion rate diagnostics.

## Tech Stack
- **Language:** Python
- **Libraries:** `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `statsmodels`, `openpyxl`

## Key Results (A/B Test)

| Metric | Control | Experiment | Difference | Test Statistic | p-value | Significant (α = 0.05) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Trip Conversion Rate** (Aggregate) | 79.75% (47,411 / 59,448) | 79.91% (47,335 / 59,233) | +0.16 pp | Z = 0.6919 | 0.4890 | No |
| **Cancellation Rate** (Aggregate) | 7.25% (4,307 / 59,448) | 7.07% (4,186 / 59,233) | -0.18 pp | Z = -1.1894 | 0.2343 | No |
| **GMV per Trip** (Daily Average) | 300.24 | 295.34 | -4.90 | t = -2.7202 | 0.0092 | Yes (Decrease) |

## Conclusion & Recommendation
- **Do not roll out** the experiment as currently configured.
- The experiment did not produce a statistically significant lift in trip conversion rate (`p = 0.4890`) or a statistically significant reduction in cancellation rate (`p = 0.2343`).
- Daily average **GMV per trip** dropped significantly by approximately **4.90** per trip (`p = 0.0092`).
- **Next Step:** Investigate the root cause of the lower `gmv_per_trip` in the Experiment group before running a follow-up test.
