# Vendor Performance & Sales Analytics Dashboard

End-to-end analysis of vendor purchasing, sales, and profitability data — from raw data ingestion into SQLite, through exploratory analysis and hypothesis testing in Python, to an interactive Power BI dashboard for vendor decision-making.

## Problem Statement

Businesses purchase from multiple vendors at different prices, volumes, and payment terms. Without consolidated visibility, it's hard to answer basic but critical questions:
- Which vendors and brands actually drive profitability, not just sales volume?
- Which vendors are sitting on slow-moving stock that's locking up capital?
- Does buying in bulk really reduce unit cost, and by how much?
- Is the profit margin gap between high and low performing vendors statistically real, or just noise?

This project builds a reusable data pipeline and dashboard to answer these questions from raw transactional data.

## Tech Stack

- **Python** (Pandas, NumPy, SQLAlchemy) — data ingestion, cleaning, transformation
- **SQLite** — lightweight relational database for staging and summary tables
- **SQL** — CTE-based aggregation queries joining purchases, sales, and freight data
- **Power BI** — interactive dashboard for vendor performance reporting
- **Statistics** — confidence intervals and hypothesis testing (t-test) on profit margins
- **Jupyter Notebook** — exploratory data analysis and insight generation

## Project Structure

```
vendor-performance-analysis/
│
├── data/                                  # raw CSVs (not included — see Data section below)
├── notebooks/
│   ├── Exploratory_Data_Analysis.ipynb    # initial table exploration, schema understanding
│   └── Vendor_Performance_Analysis.ipynb  # summary stats, correlation, hypothesis testing
├── scripts/
│   ├── ingestion_db.py                    # loads raw CSVs into SQLite
│   └── get_vendor_summary.py              # builds & cleans the vendor sales summary table
├── dashboard/
│   └── vendor-analytics-dashboard_2.pbix  # Power BI dashboard
├── images/                                # dashboard screenshots
├── requirements.txt
└── README.md
```

## Pipeline Overview

1. **Ingestion** (`ingestion_db.py`) — reads raw CSV files (purchases, sales, vendor invoices, purchase prices) and loads them into a local SQLite database (`inventory.db`).
2. **Summary table creation** (`get_vendor_summary.py`) — a CTE-based SQL query joins purchase, sales, and freight data per vendor/brand into a single `vendor_sales_summary` table, avoiding repeated expensive joins for downstream reporting.
3. **Data cleaning** — handles missing values, strips whitespace from categorical fields, fixes data types, and derives key metrics:
   - `GrossProfit` = Total Sales − Total Purchase
   - `ProfitMargin` = Gross Profit / Total Sales × 100
   - `StockTurnover` = Total Sales Quantity / Total Purchase Quantity
   - `SalesPurchaseRatio` = Total Sales / Total Purchase
4. **Exploratory analysis** — distribution checks, outlier detection, and correlation analysis on the cleaned summary table.
5. **Dashboard** — the cleaned summary table feeds a Power BI dashboard for interactive vendor-level reporting.

## Key Insights

**Data quality findings**
- Some products had zero sales despite being purchased — indicating slow-moving or obsolete stock.
- Negative gross profit on some transactions, pointing to items sold below purchase cost.
- Freight costs varied enormously (from under $1 to over $250,000 per vendor), suggesting logistics inefficiencies for some vendors.

**Bulk purchasing impact**
- Vendors placing large orders paid the lowest unit price (~$10.78/unit) — roughly a 72% reduction in unit cost compared to small orders, confirming that bulk-buying strategies materially improve margins.

**Correlation analysis**
- Total purchase quantity and total sales quantity were almost perfectly correlated (0.999), indicating efficient inventory turnover overall.
- Purchase price had a negligible correlation with sales revenue or profit, meaning higher-priced products don't necessarily sell better or worse.
- Profit margin was negatively correlated with sales price (-0.179), suggesting competitive pricing pressure compresses margins as prices rise.

**Vendor segmentation**
- Low-performing vendors (by sales volume) had a significantly higher profit margin confidence interval (40.5%–42.6%) than top-performing vendors (30.7%–31.6%) — likely due to premium pricing or lower operating costs, but at the expense of volume.
- A hypothesis test was run to confirm whether this margin gap between top and low performers is statistically significant rather than coincidental.

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/shivampatil18/vendor-performance-analysis.git
cd vendor-performance-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Add raw CSVs to the data/ folder, then run ingestion
python scripts/ingestion_db.py

# 4. Build the vendor summary table
python scripts/get_vendor_summary.py

# 5. Open the notebooks for EDA, or open dashboard/vendor-analytics-dashboard_2.pbix in Power BI
```

## Data

Raw CSV files are not included in this repo (size/privacy). The pipeline expects a `data/` folder containing the source tables: `purchases`, `purchase_prices`, `vendor_invoice`, and `sales`. Update `ingestion_db.py`'s `data/` path if your files are elsewhere.

## Author

**Shivam Patil**
[LinkedIn](https://linkedin.com/in/shivampatil18) · [GitHub](https://github.com/shivampatil18)
