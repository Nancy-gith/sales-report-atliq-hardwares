# AtliQ Hardwares — Sales & P&L Analysis

A sales performance and profitability (P&L) analysis for **AtliQ Hardwares**, built using Excel Pivot Tables and Power Pivot on the [Codebasics](https://codebasics.io/) AtliQ Hardwares case study dataset.

The goal was to turn raw transactional and dimension tables into executive-ready reports — Net Sales, COGS, and Gross Margin broken down by fiscal year, month, region, market, customer, and division.

---

## 📂 Repository Structure

```
├── data/                          # Raw source tables (dimension + fact)
│   ├── dim_customer.csv
│   ├── dim_market.csv
│   ├── dim_product.csv
│   └── fact_monthly_sales.csv
│
├── reports/                       # Final reports exported as PDF
│   ├── sales_report.pdf
│   ├── PL_by_FY.pdf
│   ├── PL_by_Months.pdf
│   └── marketperformance_vs_target.pdf
│
└── source/                        # Working Excel file with Pivot Tables
    └── sales_report.xlsx
```

---

## 🛠 Tools & Skills Used
- **Excel Pivot Tables & Pivot Charts**
- **Slicers & Filters** — region, market, customer, division, fiscal year
- **Fiscal quarter/month grouping**
- **Page Layout & Print Formatting** — landscape, scale-to-fit, for clean PDF exports
- **Data modeling** across 4 relational tables (1 fact + 3 dimension tables)

---

## 📊 Reports Included

| Report | Description |
|---|---|
| **sales_report.pdf** | Overview of overall sales performance |
| **P&L by FY.pdf** | Profit & Loss statement (Net Sales, COGS, Gross Margin, Gross Margin %) broken down by fiscal year |
| **P&L by Months.pdf** | Same P&L metrics broken down by fiscal month/quarter |
| **marketperformance_vs_target.pdf** | Market-wise performance compared against sales targets |

---

## 🔍 Process
1. Loaded and connected `fact_monthly_sales.csv` with the three dimension tables (`dim_customer`, `dim_market`, `dim_product`) using Excel's data model
2. Built Pivot Tables with filters for region, market, customer, division, and fiscal year
3. Grouped time data into fiscal quarters and months
4. Calculated key metrics: **Net Sales, COGS, Gross Margin, Gross Margin %**
5. Formatted each report for print/export — landscape orientation, scale-to-fit — and exported to PDF

---

## 📁 Data Source
Dataset: [Codebasics AtliQ Hardwares](https://codebasics.io/) case study — used for practice/portfolio purposes.

---

## 📌 Notes
This project was built to practice pivot-table-driven reporting, data modeling, and executive-style dashboard/report formatting.
