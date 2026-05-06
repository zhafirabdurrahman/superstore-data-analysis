# Superstore Sales Analytics — Data Analyst Portfolio Project

A comprehensive end-to-end data analytics project built on the Superstore retail dataset (9,994 orders, 21 variables, United States, 2014–2017). This project demonstrates the full data analyst workflow: data cleaning, exploratory analysis, statistical testing, customer segmentation, and interactive data visualization.

---

## Project Files

| File | Description |
|---|---|
| `Sample - Superstore.csv` | Raw dataset (source data) |
| `Superstore_Analysis.ipynb` | Full Jupyter Notebook with analysis and insights |
| `Superstore_Dashboard.html` | Interactive dashboard (open in any browser) |
| `README.md` | This file |

---

## Skills Demonstrated

- **Data Wrangling** — parsing dates, feature engineering (lead time, quarter, RFM scores), handling skewed distributions
- **Exploratory Data Analysis** — distribution analysis, outlier detection, categorical breakdowns
- **Descriptive Statistics** — mean, median, skewness, kurtosis, coefficient of variation, percentile analysis
- **Time Series Analysis** — monthly trend decomposition, seasonality by quarter, year-over-year growth rates
- **Statistical Hypothesis Testing** — Kruskal-Wallis test, Mann-Whitney U test, pairwise comparisons
- **Customer Segmentation** — RFM scoring (Recency, Frequency, Monetary), behavioral segment profiling
- **Correlation Analysis** — Pearson correlation matrix, identifying key profit drivers
- **Data Visualization** — Matplotlib, Seaborn, Plotly (static + interactive charts)
- **Business Communication** — actionable recommendations derived from data findings

---

## Key Findings

- Total revenue of **$2.3M** over 4 years with consistent ~20% YoY growth, but profit growth is lagging, signaling margin compression.
- **Q4 is consistently the strongest quarter** across all years; Q1 is the weakest — a clear seasonal pattern.
- **Technology** is the most profitable category; **Furniture** generates the lowest margin (~2.5%).
- **Tables** and **Bookcases** are the only loss-making sub-categories — driven by excessive discounting.
- Discount impact is statistically proven: orders with discounts above **20%** are on average unprofitable (p < 0.001).
- The **West region** leads in both revenue ($725K) and margin; **Central** has the lowest margin despite moderate revenue.
- RFM analysis reveals that **~30% of customers** (Champions + Loyal) generate **over 50% of revenue**, while ~35% of customers are At Risk or Lost.

---

## Tools & Libraries

- **Python 3** — pandas, numpy, scipy, matplotlib, seaborn, plotly
- **Jupyter Notebook**
- **Plotly** for interactive dashboard

---

## How to Run

1. Open `Superstore_Dashboard.html` in any modern browser for the interactive dashboard (no installation required).
2. To run the notebook: install dependencies (`pip install pandas numpy matplotlib seaborn scipy plotly`) then open `Superstore_Analysis.ipynb` in Jupyter Lab or Jupyter Notebook.
3. Place `Sample - Superstore.csv` in the same directory as the notebook before running.

---

*Built by Zhafir — Data Analyst Portfolio, 2026*
