# Data Analyst Interview Preparation

## Technical Questions

### 1. Explain a `LEFT JOIN` and when you use it instead of an `INNER JOIN`
A `LEFT JOIN` returns all rows from the left table and matching rows from the right table, filling non-matching right-side columns with `NULL`. Use it when you must keep every entity on the left—such as listing all registered users or acquisition channels even if they have zero transactions (`WHERE right_table.id IS NULL` also finds unmatched rows). An `INNER JOIN` keeps only rows with matches in both tables.

### 2. How do you handle missing data (`NULL` or `NaN`)?
First, check why data is missing and how much is affected rather than blindly dropping rows. Use `IS NULL` / `IS NOT NULL` in SQL and `COALESCE()` when a fallback default makes sense (such as `0` for missing transaction totals). In pandas, inspect missingness per column, drop rows only when critical keys/targets are absent, impute numeric/categorical gaps only when domain-appropriate, and log every decision so downstream KPIs are not distorted.

### 3. Mean versus median: when do you use each?
The **mean** is the arithmetic average and uses every value, making it sensitive to skew and extreme outliers. The **median** is the middle value (50th percentile) and stays stable under skewed distributions—such as transaction amounts, payment values, or delivery times. In skewed financial or operational data, report the median alongside the mean to avoid a misleadingly high average.

### 4. What does a $p$-value mean in an A/B test?
A $p$-value is the probability of observing a difference at least as extreme as the sample result **assuming the null hypothesis ($H_0$, no true effect) is true**. A $p$-value below $\alpha$ (commonly `0.05`) suggests the difference is unlikely to be pure random noise, though it does **not** measure effect size or practical business value—always pair it with lift, a confidence interval, and cost/operational context.

### 5. How would you investigate a sudden drop in sales or transaction volume?
1. **Verify data & pipeline health:** Confirm logging didn't break, duplicate, or delay timestamps, and check for partial-period cutoffs.
2. **Segment the drop:** Break volume down by date/hour, product, region/county, acquisition channel, and new vs. returning users to isolate where the drop occurred.
3. **Decompose the metric:** Check whether the drop comes from fewer active users, lower conversion, smaller average order/transaction value, or higher churn.
4. **Check external & product triggers:** Look for UI/checkout bugs, payment gateway outages, pricing/fee changes, or seasonal/calendar shifts, then recommend targeted fixes or experiments.

---

## Behavioural Questions (STAR Method)

### STAR Story 1: End-to-End Data Cleaning & Experiment Evaluation Under Tight Deadlines
- **Situation:** PesaPap's growth team needed validated mobile-money KPIs and an evaluation of a simplified sign-up screen (**Group B**) versus the existing flow (**Group A**), while raw transaction logs contained pre-signup timestamp anomalies (`txn_date < signup_date`).
- **Task:** Audit data quality, build a reproducible SQLite and Python analysis pipeline, segment user value and retention, and deliver a clear rollout recommendation.
- **Action:** Built a reusable cleaning pipeline (`src/cleaning.py`) with transformation logging and SHA-256 user ID pseudonymisation, ran SQL (`JOIN`, `GROUP BY ... HAVING`, window functions) via `pd.read_sql`, computed RFM and cohort retention tables, and evaluated conversion lift with a chi-square test and 95% confidence interval.
- **Result:** Delivered a reproducible repository, executive summary, visual report, and stakeholder workbook quantifying conversion lift and flagging incomplete period cutoffs so leadership could roll out Group B with clear post-launch guardrails.

### STAR Story 2: Automating & Structuring Analytical Workflows Across Multiple Projects
- **Situation:** Across weekly analytics assignments and Python/SQL projects, manual copy-pasting and inconsistent script structure made reproducing results slow and error-prone.
- **Task:** Standardise data loading, validation, and exploratory/statistical workflows so any reviewer or teammate could re-run analyses cleanly from scratch.
- **Action:** Structured scripts and notebooks around explicit schemas, deterministic seeds, SQL queries paired with pandas checks, and clear metric definitions before generating charts and summary tables.
- **Result:** Created clean, reproducible repositories with documented setup steps, reducing rework during review and preparing clear, quantified project stories for technical interviews.
