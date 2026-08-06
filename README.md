# 📊 AtliQ Hardwares — Sales & P&L Analysis

Sales performance and profitability (P&L) analysis for **AtliQ Hardwares**, built entirely in Excel using Pivot Tables and data modeling on the [Codebasics](https://codebasics.io/) AtliQ Hardwares case study dataset.

Raw fact/dimension tables were modeled and transformed into executive-ready reports — tracking Net Sales, COGS, and Gross Margin across fiscal years, months, regions, markets, customers, and divisions.

---

## 🧰 Tools & Techniques
`Excel` · `Pivot Tables` · `Data Modeling` · `Slicers & Filters` · `Fiscal Time Grouping` · `Print/Page Layout Formatting`

---

## 📁 Repository Structure

```
├── Data/                          # Raw dimension + fact tables
│   ├── dim_customer.csv
│   ├── dim_market.csv
│   ├── dim_product.csv
│   └── fact_monthly_sales.csv
│
├── Reports/                        # Final reports (PDF)
│   ├── sales_report.pdf
│   ├── P&L by FY.pdf
│   ├── P&L by Months.pdf
│   └── marketperformance vs target.pdf
│
└── source/
    └── sales_report.xlsx          # Working file with Pivot Tables
```

---

## 📈 Reports

| Report | What it shows |
|---|---|
| [**sales_report.pdf**](Reports/sales_report.pdf) | Overall sales performance summary |
| [**P&L by FY.pdf**](Reports/P&L%20by%20FY.pdf) | Net Sales, COGS, Gross Margin & Gross Margin % by fiscal year |
| [**P&L by Months.pdf**](Reports/P&L%20by%20Months.pdf) | Same P&L metrics, broken down by fiscal month/quarter |
| [**marketperformance vs target.pdf**](Reports/marketperformance%20vs%20target.pdf) | Market-wise performance vs. sales targets |

---

## 🔍 Process
1. Connected `fact_monthly_sales.csv` with `dim_customer`, `dim_market`, and `dim_product` via Excel's data model
2. Built Pivot Tables with slicers for region, market, customer, division, and fiscal year
3. Grouped fiscal months into quarters for trend reporting
4. Calculated **Net Sales, COGS, Gross Margin, Gross Margin %**
5. Formatted reports (landscape, scale-to-fit) and exported to PDF

---

## 📚 Data Source
[Codebasics AtliQ Hardwares](https://codebasics.io/) case study dataset — used for practice/portfolio purposes.
