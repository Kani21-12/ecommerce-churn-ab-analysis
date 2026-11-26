# E-Commerce Churn, RFM Segmentation & A/B Pricing Analysis

## Overview
This project analyzes a 2,500-customer e-commerce dataset using **SQLite** and **Python** (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`) to answer three core business questions:
1. **Customer Value & Retention:** Which customer segments drive the most revenue, and where is high-value churn risk concentrated?
2. **Churn Drivers:** How do support ticket volume and purchase recency/inactivity relate to customer churn?
3. **Promotional Trade-Offs:** Does a 15% promotional discount improve order conversion enough to justify its impact on net profit margin?

## Tech Stack & Methodology
* **Data Generation & Storage:** Python simulation (`2,500` customers across *Electronics*, *Fashion*, *Home & Kitchen*, and *Beauty*) exported to `customers_ab_data.csv` and loaded into SQLite (`ecommerce.db`).
* **RFM Segmentation (SQL):** Used Common Table Expressions (CTEs) and `NTILE(4)` window functions across Recency (`recency_days`), Frequency (`total_orders`), and Monetary (`total_spend`) to group customers into *Champions*, *Loyal / Potential*, *At-Risk High Value*, and *Hibernating / Low Value*.
* **Churn Diagnostics (SQL):** Aggregated churn rates and average customer spend across support ticket tiers (`0-1 Tickets` vs. `2+ Tickets`) and activity windows (`Active <=60d` vs. `Inactive >60d`).
* **A/B Hypothesis Testing (Python / `scipy`):** Evaluated conversion rate lift with a Chi-square test and net margin per converted order with a Welch's two-sample t-test comparing `Control` vs. `15%_Promo`.

## Key Findings

### 1. RFM Customer Segmentation
* **At-Risk High Value** (`611` customers, `24.4%` of base) generates **$298,588.06** (`35.7%` of total revenue) with a **29.8%** churn rate.
* **Champions** (`526` customers, `21.0%` of base) generates **$285,652.45** (`34.2%` of total revenue) with a low **8.9%** churn rate.
* Together, *At-Risk High Value* and *Champions* account for **69.9%** of total revenue.
* **Hibernating / Low Value** (`880` customers, `35.2%`) contributes **$130,713.89** (`15.6%` revenue, `27.7%` churn), and **Loyal / Potential** (`483` customers, `19.3%`) contributes **$120,552.79** (`14.4%` revenue, `13.5%` churn).

![RFM Segmentation: Customer Share vs. Revenue Share](rfm_revenue_share.png)

### 2. Churn Drivers
* Customers with **2+ support tickets** and **>60 days inactivity** (`149` customers) show a **67.8%** churn rate.
* Inactive customers (`>60d`) with **0–1 support tickets** (`530` customers) show a **42.3%** churn rate.
* Active customers (`<=60d`) with **2+ support tickets** (`338` customers) show a **29.0%** churn rate.
* Active customers (`<=60d`) with **0–1 support tickets** (`1,483` customers) show the lowest churn rate at **7.8%**.

### 3. A/B Promo Experiment (`Control` vs. `15%_Promo`)
* **Conversion Rate:** Increased from **24.33%** (`Control`) to **28.69%** (`15%_Promo`), a **+4.36 percentage point** lift ($p = 0.0153$, statistically significant at $\alpha = 0.05$).
* **Net Margin per Converted Order:** Dropped from **$19.60** (`Control`) to **$12.13** (`15%_Promo`), a **-38.1%** decline ($p < 0.0001$).

![A/B Test Results: Conversion Rate vs. Avg Net Margin per Order](ab_test_results.png)

## Recommendations
* **Prioritize High-Value Retention:** Target *At-Risk High Value* accounts (`29.8%` churn) with proactive outreach and fast support resolution—especially customers showing inactivity (`>60d`) or multiple support tickets (`67.8%` churn).
* **Avoid Blanket 15% Discounts:** Because a 15% promo cuts average net margin per converted order by **38.1%** (`$19.60` to `$12.13`), reserve promotional incentives for targeted win-back or margin-positive cohorts rather than store-wide discounting.

## Repository Contents
* `ecommerce_churn_ab_analysis.ipynb` — Google Colab notebook containing data generation, SQL queries, statistical tests, and visualization code.
* `customers_ab_data.csv` — Generated 2,500-row customer and A/B experiment dataset.
* `rfm_revenue_share.png` — Chart comparing customer share vs. revenue share across RFM segments.
* `ab_test_results.png` — Side-by-side comparison of conversion rate and net margin per order across A/B groups.# ecommerce-churn-ab-analysis
E-commerce customer churn diagnostics, SQL RFM segmentation, and A/B discount experiment analysis using Python and SQLite.
