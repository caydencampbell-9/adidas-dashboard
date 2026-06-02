# Adidas US Sales Dashboard

**Managing Data Final Project · Pepperdine Graziadio MSBA · 2026**

Interactive business intelligence dashboard analyzing $899M in Adidas US sales across 2020–2021. Built two versions 1) an AI-enhanced dashboard 2) a manually coded-baseline, as an explicit comparison of human vs. AI-assisted analytical output.

---

## Dashboard Overview

| Metric | Value |
|--------|-------|
| Total Sales | $899,902,125 |
| Operating Profit | $332,134,761 |
| Units Sold | 2,478,861 |
| Records | 9,648 |
| Period | January 2020 – January 2022 |

---

## Two Versions — Explicit Comparison

### Version 1: AI-Enhanced Dashboard (`dashboard.py`)
- Dark theme with Plotly interactive visualizations
- 3-month moving average overlay on sales trend
- Dual-axis retailer chart (total sales + operating profit)
- Regression trendlines by product category on scatter plot
- Region dropdown + year radio toggle updating all charts simultaneously
- KPI summary sidebar with total sales, operating profit, units sold

### Version 2: Student-Authored Baseline (`student_dashboard.py`)
- Built by student team (Team CJS) without AI assistance
- Standard Matplotlib/Plotly charts in default color scheme
- Year toggle and product multiselect filters
- Same four chart types — different design and analytical depth
- Demonstrates what the same dataset looks like with vs. without AI-assisted development

---

## Charts & Visualizations

```
1. Monthly Sales Trend
   └── Line chart with 3-month rolling average overlay
   └── Year-over-year comparison (2020 vs 2021)
   └── Clear COVID recovery inflection point visible mid-2020

2. Total Sales by Retailer
   └── Bar chart with dual-axis operating profit line overlay
   └── West Gear: $243M | Foot Locker: $220M | Sports Direct: $178M
   └── Red reference line at $150M average threshold

3. Sales by Channel Method
   └── Donut chart: In-store 39.6% | Outlet 32.8% | Online 27.5%
   └── Online channel growing fastest YoY

4. Units Sold vs. Operating Profit
   └── Scatter plot with 6 product categories color-coded
   └── Men's Street Footwear and Athletic Footwear dominate upper range
   └── Positive correlation between units and profit across all categories
```

---

## Key Findings

- **West Gear** was the top retailer by total sales ($243M) but **Foot Locker** had a stronger operating profit margin relative to volume
- **In-store** dominated channel mix at 39.6% but **online** showed the strongest year-over-year growth trajectory
- **Men's Street Footwear** led both units sold and operating profit — highest-value product category
- Clear **COVID recovery inflection** visible in monthly trend: sharp dip mid-2020 followed by sustained growth into 2021
- **Sports Direct** had the steepest operating profit decline relative to sales volume — margin compression visible on dual-axis chart

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core analysis and dashboard logic |
| Streamlit | Interactive web app framework |
| Plotly Express | Interactive charts (AI-enhanced version) |
| Matplotlib | Static charts (student version) |
| Pandas | Data loading, cleaning, aggregation |
| NumPy | Rolling averages and numerical ops |

---

## Repository Structure

```
├── dashboard.py                    # AI-enhanced version (Plotly, dark theme)
├── student_dashboard.py            # Student-authored baseline (Team CJS)
├── Adidas US Sales.xlsx            # Source dataset (9,648 records)
├── student_dashboard_picture.png   # Dashboard screenshot
└── README.md
```

---

## Running Locally

```bash
pip install streamlit plotly pandas numpy openpyxl
streamlit run dashboard.py
```

Dashboard opens at `http://localhost:8501`

To run the student version:
```bash
streamlit run student_dashboard.py
```

---

## Dataset

**Adidas US Sales 2020–2021** — publicly available dataset covering:
- 6 retailers: West Gear, Foot Locker, Sports Direct, Kohl's, Amazon, Walmart
- 6 product categories: Men's/Women's Street Footwear, Athletic Footwear, Apparel
- 5 US regions with state-level breakdown
- 3 sales channels: In-store, Outlet, Online
- Monthly granularity across 2020–2021

---

*Pepperdine Graziadio MSBA · Managing Data · 2026*
