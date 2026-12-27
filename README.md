# Zippto Night Delivery Analysis

**An End-to-End Data Analytics Project | Python • PostgreSQL • Power BI**

## Project Overview

Zippto Night Delivery Analysis is a data analytics project focused on evaluating the operational performance and profitability of late-night food delivery services in India.

The project analyzes 340K+ raw order records across four cities to understand customer behaviour, delivery performance, refunds, contribution margins, and the impact of free delivery experiments.

The primary objective is to identify whether night-time delivery operations are financially sustainable and uncover opportunities to improve profitability.

## Business Objectives

- Analyze Day vs Night delivery performance.
- Evaluate city-wise revenue and net GMV.
- Calculate Average Order Value (AOV).
- Measure on-time delivery performance.
- Analyze refunds and customer repeat behaviour.
- Calculate contribution margin per order.
- Identify cities with poor night-delivery profitability.
- Evaluate the impact of free delivery through A/B testing.

## Dataset Overview

The project uses the **Zippto Night Owl Dataset v1.1**, containing:

| Dataset | Description |
|---|---|
| orders.csv | Order transactions and delivery information |
| customers.csv | Customer information |
| stores.csv | Store and night-operation details |
| riders.csv | Rider information |
| cost_rider_by_hour.csv | Hourly rider costs |
| cost_sheet.json | Business cost assumptions |
| experiment_assignment.csv | A/B experiment groups |

- Raw order records: 340,249
- Analysis cities: 4
- Analysis period: August–November 2026
- Final cleaned order records: 335,647

## Tech Stack

- **Python:** Data cleaning, preprocessing, EDA and statistical analysis.
- **Pandas & NumPy:** Data manipulation and analysis.
- **Matplotlib & Seaborn:** Data visualization.
- **Jupyter Notebook:** Exploratory analysis and unit economics.
- **PostgreSQL:** Database management and SQL analysis (in progress).
- **Power BI:** Interactive dashboard development (upcoming).

## Project Workflow

1. Dataset exploration and understanding.
2. Data cleaning and preprocessing.
3. Duplicate and test-order removal.
4. City-name standardization.
5. Timestamp conversion from UTC to IST.
6. Refund reconciliation.
7. Day vs Night performance analysis.
8. Unit economics and contribution margin calculation.
9. A/B testing and statistical evaluation.
10. PostgreSQL validation and Power BI dashboard development.

## Key Business Findings

| Metric | Day | Night |
|---|---:|---:|
| Delivered Orders | 144,383 | 29,343 |
| Average Order Value | ₹575.30 | ₹475.08 |
| On-Time Delivery | 66.58% | 80.31% |
| Refund Rate | 1.81% | 2.72% |
| Contribution Margin / Order | ₹94.88 | -₹25.62 |

### Important Insights

- Night orders contributed **16.89%** of delivered orders since launch.
- Night AOV was lower than Day AOV.
- Night delivery had better on-time performance but a higher refund rate.
- Night operations generated a negative contribution margin of approximately ₹25.62 per order.
- Hyderabad recorded the lowest night contribution margin per order at approximately -₹56.49.
- Night customer repeat rate was 85.72% among customers with at least one delivered night order.

### A/B Experiment Findings

The free-delivery experiment showed:

- Control group: 0.650 night orders per customer.
- Free-delivery group: 0.747 night orders per customer.
- Relative order-frequency lift: **14.85%**.
- The observed difference was statistically significant (p < 0.001).

This indicates increased order frequency, but does not independently establish an improvement in profitability.

## Repository Structure

```text
Zippto-Night-Delivery-Analysis/
│
├── data/
│   ├── raw/
│   │   ├── orders.csv
│   │   ├── customers.csv
│   │   ├── stores.csv
│   │   ├── riders.csv
│   │   ├── experiment_assignment.csv
│   │   ├── cost_rider_by_hour.csv
│   │   ├── cost_sheet.json
│   │   └── questions.md
│   │
│   └── cleaned/
│       ├── orders_cleaned.csv
│       ├── customers_cleaned.csv
│       └── experiment_cleaned.csv
│
├── notebooks/
│   ├── Data_Exploration.ipynb
│   └── Unit_economics.ipynb
│
├── sql/
├── dashboard/
├── reports/
├── .gitignore
└── README.md
```

## Project Status

- [x] Dataset exploration
- [x] Data cleaning and preprocessing
- [x] Exploratory data analysis
- [x] Unit economics analysis
- [x] A/B experiment evaluation
- [ ] PostgreSQL data import and SQL validation
- [ ] Power BI interactive dashboard
- [ ] Final project report

## Future Improvements

- Build an interactive Power BI dashboard.
- Complete SQL-based business analysis.
- Develop city-wise and hourly profitability visualizations.
- Prepare a comprehensive business analysis report.

## Conclusion

The analysis highlights an important business challenge for Zippto: although night deliveries demonstrate strong repeat behaviour and better on-time delivery performance, their current unit economics are negative.

The findings suggest that improving night-order economics requires better cost optimization, refund reduction, and city-level operational strategies.

---

**Project Category:** Data Analytics | Business Intelligence | Unit Economics

**Author:** Prince Anand

**GitHub:** [prince3822](https://github.com/prince3822)
