# 📊 AtliQ Hardwares — Sales & Finance (P&L) Analytics

End-to-end B2B sales performance and profitability (P&L) analytics solution for **AtliQ Hardwares**, built in **Microsoft Excel** using **Power Query ETL, Power Pivot Data Modeling, and DAX**. Transforms raw multi-table transactional data across Brick & Mortar and E-Commerce channels into executive-ready reports tracking **Net Sales, COGS, Gross Margin ($ / %)**, and **Target Variance** across AtliQ's **September–August fiscal calendar**.

---

## 🖼️ Executive Report Preview

[Market Performance vs Target]
<img width="560" height="687" alt="image" src="https://github.com/user-attachments/assets/acdaa7f7-abab-4707-a83f-a2f515a93928" />



---

## 💡 Key Business Insights
* **Market Target Shortfall (`-$54.9M` / `-8.4%`):** Despite scaling total Net Sales from `$87.5M` (2019) and `$196.7M` (2020) to **`$598.9M` (2021)**, every market missed its 2021 target—led in absolute dollar gaps by **USA (`-$10.2M` / `-10.4%`)**, **India (`-$9.6M` / `-5.6%`)**, and **Canada (`-$5.1M` / `-12.6%`)**, while **Poland (`-15.3%`)** showed the steepest relative miss.
* **Revenue Concentration:** Top B2B partners **Amazon (`$82.1M`)** and **AtliQ Exclusive (`$61.1M`)** anchor overall sales volume, making them priority accounts for structured rebate negotiations.
* **Growth vs. Low-Base Outliers:** Separating absolute revenue from `21 vs 20 %` Data Bars prevented misinterpreting high-percentage/tiny-base outliers (such as **Nova at `+2664.9%`** growing from `$0.0M` to `$0.4M`) as primary growth drivers.
* **Holiday Seasonality & Margin Stability:** Monthly P&L tracking surfaced recurring Q1/Q2 holiday revenue peaks in **November (`$10.7M`)** and **December (`$11.4M`)** while maintaining steady **`~41.4%` Gross Margin**[cite: 2].

---

## ⚙️ Engineering & Modeling Pipeline
1. **Automated ETL (Power Query):** Enforced strict data types to self-heal `#DIV/0!` errors on refresh, audited full-dataset cardinality (Distinct vs. Unique), and used **Reference** queries with **Connection Only** staging to prevent duplicate workbook bloat.
2. **Custom Fiscal Calendar (`dim_date`):** Engineered a gap-free `dim_date` table shifting dates by +4 months (`Date.AddMonths`) to align with AtliQ's **Sep–Aug fiscal year**, paired with `Fiscal Month Number` and `Sort by Column` so months render chronologically (`Sep–Aug`) rather than alphabetically.
3. **Snowflake Data Model & DAX:** Connected fact tables (`fact_sales_monthly`, 2021 targets) to `dim_product`, `dim_date`, and `dim_market → dim_customer`. Wrote explicit `CALCULATE` and zero-safe `DIVIDE` measures for year-over-year comparisons and target variance.
4. **Executive Formatting:** Applied PivotTable-field-scoped Color Scales and Data Bars to accelerate *time-to-action*, standardized currency display to Millions (`0.0,"M"`), and configured landscape print scaling.

---

## 🧰 Tools & Technical Stack
* **ETL & Data Cleaning:** Power Query (Data Profiling, explicit data types, `Reference` + *Connection Only* staging optimization)
* **Data Modeling:** Power Pivot Snowflake Schema (`dim_market` → `dim_customer` → `fact_sales_monthly`, `dim_product`, and custom `dim_date`)
* **Calculations & Logic:** Explicit DAX Measures (`CALCULATE`, `DIVIDE`, `SUMX` + `DISTINCT`, `RELATED`), Custom Fiscal Columns (`Sort by Column`), `IFERROR`
* **Reporting & UX:** Dynamic PivotTables, Field-Scoped Conditional Formatting (Color Scales & Data Bars), Slicers, Print/Page Layout Scaling (`0.0,"M"`)

---

## 📁 Repository Structure
```text
├── Data/                                # Raw dimension & fact CSV files
│   ├── dim_customer.csv
│   ├── dim_market.csv
│   ├── dim_product.csv
│   └── fact_monthly_sales.csv
│
├── Reports/                             # Executive PDF exports
│   ├── sales_report.pdf                 # Customer Performance (2019–2021 & YoY Growth %)
│   ├── P&L by FY.pdf                    # Annual P&L Waterfall (Net Sales, COGS, GM $)
│   ├── P&L by Months.pdf                # Monthly & Quarterly Fiscal P&L Trends
│   └── marketperformance vs target.pdf  # 2021 Market Net Sales vs. Target Variance ($ & %)
│
├── Source/
│   └── sales_report.xlsx                # Complete Excel workbook (Power Query + Data Model + Reports)
│
├── market_performance_vs_target.png     # Executive report preview
└── README.md

📚 Data Source
Codebasics AtliQ Hardwares case study dataset — built for data analytics portfolio demonstration.
