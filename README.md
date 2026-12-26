# Does Academic Pedigree Pay Off in Tech Entrepreneurship?

An empirical analysis of 1,000 tech companies testing whether having founders and C-suite executives from elite universities translates into larger funding rounds, faster scaling, and successful exits—or if academic pedigree functions primarily as an initial signaling mechanism.

---

## Research Question & Motivation

> **In the tech sector, does having founders and executives from elite universities translate into larger funding rounds, faster growth, and successful exits, or is academic pedigree an overpriced signal that does not protect against company closure?**

Venture capitalists frequently rely on "pattern matching," favoring founding teams from top-tier schools as a shortcut to de-risk early-stage bets. This project evaluates whether that brand-name signal actually drives measurable business outcomes across fundraising, operational scale, M&A activity, and exit conversion.

---

## Key Findings

### 1. Balanced Cohort Split
The 1,000 companies divide almost evenly across three leadership cohorts:
* **Elite Pedigree:** 32.9% ($n = 329$)
* **Other Known University:** 32.1% ($n = 321$)
* **Undisclosed Education:** 35.0% ($n = 350$)

*Note: Disclosure rates vary notably by vertical (e.g., Biotechnology shows 44.4% undisclosed leadership education).*

### 2. Fundraising Parity Across Stages
Across 3,524 mapped funding rounds, median check sizes scale roughly 50x across venture stages, yet cohort medians remain virtually identical at every stage:

| Venture Stage | Elite Pedigree | Other Known University | Undisclosed Education |
| :--- | :---: | :---: | :---: |
| **Seed / Angel** | $1.2M | $1.1M | $1.5M |
| **Early Stage (A/B)** | $12.0M | $13.0M | $15.0M |
| **Series C+** | $65.0M | $66.8M | $65.5M |

Upper-tail mega-rounds ($1B–$10B+) appear across both Elite and Other Known University teams. Once founders enter the institutional venture pipeline, round sizes are dictated by venture stage rather than alma mater.

### 3. Downstream Divergence: Scale, M&A & Exits
While early-stage fundraising shows broad parity, academic pedigree strongly differentiates downstream operational outcomes and exit conversion:

| Metric | Elite Pedigree | Other Known University | Undisclosed Education |
| :--- | :---: | :---: | :---: |
| **100+ Employees (Org Scale)** | **83.89%** | 78.19% | 65.43% |
| **Acquirer Share (M&A Activity)** | **58.97%** (avg. 18.25 deals) | 51.71% (avg. 5.20 deals) | 39.14% (avg. 6.46 deals) |
| **$100M+ Revenue (Top-Line Scale)** | **47.72%** | 30.53% | 21.99% |
| **Successful Exit (IPO / Acquired)** | **42.55%** | 28.97% | 25.14% |
| **Recorded Closures** | 0.00% | 0.00% | 1.14% |

---

## Dataset & Schema

The analysis uses relational Crunchbase records stored in `2627MBD41_Project_Dataset.xlsx` across four worksheets:

| Worksheet | Rows | Columns | Unique Companies | Overlap with `COMPANY` | Missing Cells |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`COMPANY`** | 1,000 | 8 | 1,000 | 100.0% | 0 |
| **`INVESTMENT`** | 5,937 | 5 | 935 | 93.5% | 0 |
| **`ACQUISITION`** | 5,289 | 5 | 497 | 49.7% | 0 |
| **`EMPLOYEE`** | 20,702 | 4 | 964 | 96.4% | 14,118 (`ATTENDED_SCHOOLS`) |

*Out of 20,702 raw employee records, regex/keyword filtering isolates **4,550** founders and C-suite executives across **935** companies (**1,722** CEO/Founders and **2,828** Other C-Suite/Presidents), of whom **1,907** have disclosed university histories.*

---

## Methodology & Analytical Phases

Because venture capital data spans four orders of magnitude ($10K to $10B+), this analysis pairs non-parametric metrics (medians and interquartile ranges) with logarithmic distribution visualizations and preserves an explicit `Undisclosed Education` baseline cohort to avoid missing-data bias.

1. **Phase 1: Data Cleaning, Cohort Building & Firmographic Baseline (Sub-questions 1–7)**
   Schema auditing, cross-table key reconciliation, leadership filtering via regex on `JOB_TITLES`, education missingness checks, and deterministic university mapping against a global elite institution list.
2. **Phase 2: The Fundraising Premium (Sub-questions 8–12)**
   Merging cohorts with `INVESTMENT` records, standardizing stage labels (`Seed/Angel`, `Early Stage A/B`, `Series C+`), stage-level pivot tables, time-to-Series A velocity, and round frequency.
3. **Phase 3: Operational Scaling & Inorganic Growth (Sub-questions 13–15)**
   Cross-tabulating cohorts against ordinal `REVENUE_RANGE` brackets, `EMPLOYEE_NUMBER` tiers, and M&A transaction records from `ACQUISITION`.
4. **Phase 4: The Ultimate Verdict — Exits vs. Closures (Sub-questions 16–18)**
   Evaluating terminal status (`EXITED_ON` vs. `CLOSED_ON`), capital efficiency (median total capital raised per exit: ~$325M for Elite vs. ~$318M for Other Known University), and profiling the highest-funded failures/unexited outliers.

---

## Tech Stack & Getting Started

### Requirements
* Python 3.x
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `openpyxl` (for reading `.xlsx` files via `pandas.read_excel`)

### Running the Notebook
1. Clone this repository or open the `.ipynb` file in **Google Colab** or **Jupyter Notebook**.
2. Place `2627MBD41_Project_Dataset.xlsx` in your working directory (or update the `file_path` variable in the data loading cell; the notebook defaults to `/content/2627MBD41_Project_Dataset.xlsx`).
3. Run all cells sequentially to reproduce the executive scorecard, audit tables, and phase-by-phase analysis.

---

## Limitations & Future Work

* **Conditional Sample:** This study evaluates 1,000 companies tracked in Crunchbase rather than base-rate startup survival across the entire economy (hence the near-zero closure rate).
* **Survival Analysis:** Incorporate time-to-exit and IPO/M&A conversion velocity modeling to test whether elite pedigree accelerates deal velocity even when check sizes remain equal.
* **Investor-Tier Weighting:** Add Tier-1 vs. non-Tier-1 VC participation to isolate the signaling effect of elite investor syndicates[cite: 5].
