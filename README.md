# Gold Price Market Analysis (2010–2025)

An end-to-end data analysis project examining 14 years of daily gold price movements,
built to demonstrate applied data analytics skills relevant to the mining and financial services sectors.

---

## Project overview

Gold is the cornerstone commodity of Ghana's economy and a key revenue driver for major
mining operators including Newmont, Gold Fields, and AngloGold Ashanti. Understanding
what drives gold price volatility — and when — is critical for financial planning, hedging
strategy, and operational decision-making across the mining value chain.

This project analyses daily XAU/USD price data from 2010 to 2025, identifying long-term
trends, seasonal patterns, and the impact of major geopolitical and macroeconomic events
on gold market behaviour.

---

## Key findings

- Gold appreciated **488%** from January 2010 ($1,226/oz) to its 2024 peak ($2,389/oz)
- The **COVID-19 demand shock** (March 2020) caused the sharpest single-week price drop
  in the dataset — a 12% decline — before triggering a safe-haven rally to a then-record
  $2,067/oz by August 2020
- The **Russia-Ukraine war** (February 2022) drove a sustained price floor above $1,800/oz
  as investors priced in prolonged geopolitical risk
- Gold prices show a **consistent seasonal pattern**: prices tend to be strongest in
  January–February and weakest in June–July, relevant for procurement and hedging timing
- The **1-year rolling average** crossed above $2,000/oz for the first time in April 2023
  and has remained above that threshold — a structural shift in the market floor

---

## Dashboard

An interactive Power BI dashboard accompanies this analysis, featuring:

- Live price trend chart with 90-day and 1-year rolling averages
- Annual average price comparison (2010–2025)
- Seasonal price pattern by month
- Top 10 worst single-day price drops with dates and percentage changes
- Interactive year slicer to filter all visuals by date range

**View the live dashboard:** [https://drive.google.com/file/d/1669D5KCHf17mw4wahzRp3Q_lLMrf0uNn/view?usp=drive_link]

---

## Repository contents

```
gold-price-analysis/
│
├── gold_analysis.ipynb        # Full Jupyter Notebook — cleaning, analysis, charts
├── gold_price_clean.xlsx      # Cleaned dataset exported for Power BI
├── yearly_summary.xlsx        # Annual average, max, min, and volatility by year
├── worst_days.xlsx            # Top 10 largest single-day price drops
│
├── charts/
│   ├── chart1_price_trend.png     # 14-year price trend with rolling averages
│   ├── chart2_annual_avg.png      # Average price by year (bar chart)
│   └── chart3_seasonal.png        # Average price by month (seasonal pattern)
│
└── README.md
```

---

## Tools and methodology

| Tool | Purpose |
|------|---------|
| Python (pandas) | Data loading, cleaning, feature engineering |
| Matplotlib / Seaborn | Exploratory and presentation-quality charts |
| Jupyter Notebook | Reproducible, documented analysis workflow |
| Power BI Desktop | Interactive dashboard and business reporting |
| Excel | Structured data export and secondary validation |

**Data source:** XAU/USD Historical Price Data — Kaggle
(Original source: forex market data, daily OHLCV format)

**Analysis period:** 1 January 2010 – December 2025
**Data points:** ~3,650 trading days

---

## Business relevance

This analysis is directly applicable to roles in:

- **Mining sector** — financial planning, revenue forecasting, hedging strategy
- **Auditing & financial services** — commodity exposure assessment, risk reporting
- **Investment & trading** — market timing, trend analysis, volatility modelling

The analytical approach used here — cleaning raw market data, engineering features,
identifying structural trends, and presenting findings in a business-ready dashboard —
mirrors the workflow used by data analysts at firms including Newmont Ghana, Gold Fields,
PwC Ghana, and Deloitte West Africa.

---

## How to run the notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/adjaye11/g0ld-price-analysis?tab=readme-ov-file#g0ld-price-analysis
   cd gold-price-analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn openpyxl jupyter
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open `gold_analysis.ipynb` and run all cells in order.

---

## About

Built by Adjaye Emmanuel Charles Owusu, a data analyst based in Accra, Ghana, with a focus on applying
data analytics to the mining, oil & gas, and financial services sectors across the world.

Open to opportunities in data analysis, business intelligence, and financial reporting
within the natural resources and professional services industries.

**Connect:** www.linkedin.com/in/charles-adjaye-684204332 | charlesadjaye7@gmail.com
