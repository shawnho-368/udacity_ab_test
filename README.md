# A/B Test Analysis: E-Commerce Landing Page

## Overview

This project analyzes the results of an A/B test run by an e-commerce company to determine whether a newly designed landing page drives higher user conversions than the existing one. The analysis covers exploratory data analysis, temporal trends, and a two-tailed z-test for proportions to support a data-driven ship/don't-ship recommendation.

**Business Question:** Should the company implement the new landing page, retain the old one, or continue running the experiment before deciding?

---

## Dataset

The dataset (`ab_data.csv`) contains approximately 290,000 user records from a 22-day experiment. Each row represents a single user session with the following fields:

| Column | Description |
|---|---|
| `user_id` | Unique identifier for each user |
| `timestamp` | Date and time of the session |
| `group` | Whether the user was in the `control` or `treatment` group |
| `landing_page` | Whether the user saw the `old_page` or `new_page` |
| `converted` | Binary outcome — 1 if the user converted, 0 if not |

**Data note:** A small number of rows contained mismatched group/page assignments and were excluded prior to analysis.

---

## Project Structure

```
udacity_ab_test/
│
├── data/
│   └── ab_data.csv
│
├── udacity_ab_test.ipynb
├── README.md
├── .gitignore
└── LICENSE
```

---

## Methodology

1. **Data Cleaning** — Filtered to valid group/page combinations only
2. **Exploratory Data Analysis** — Baseline conversion rates and temporal trends by day and hour
3. **Hypothesis Testing** — Two-tailed z-test for proportions at α = 0.05
4. **Recommendation** — Ship/don't-ship decision grounded in both statistical and practical significance

---

## Key Findings

- Control group conversion rate: **12.04%**
- Treatment group conversion rate: **11.88%**
- Observed difference: **0.16 percentage points**
- Z-statistic: **1.31** (critical value: ±1.96)
- P-value: **0.19** (significance threshold: 0.05)

The result is not statistically significant. We fail to reject the null hypothesis that the two pages perform equally. The recommendation is to **retain the existing landing page**. Doing additional qualitative or exploratory work to identify which landing page features actually drive conversion would be the appropriate next step. Approaches could include user interviews, heatmap analysis, or session recordings — each of which would inform a more targeted follow-up experiment.

---

## Tools & Libraries

- Python 3.13
- pandas
- numpy
- seaborn
- matplotlib
- statsmodels
- pathlib

---

## Data Source

Dataset provided by Udacity as part of the Data Analyst Nanodegree program.
