# 🛒 E-Commerce Sales & Profit Analysis | SQL + Python + Power BI

![Executive Overview](dashboard/overview.png)

## 📌 Project Overview
An end-to-end data analytics project analyzing **9,800+ e-commerce orders** across 4 regions and 3 product categories.  
Built using **SQL** for querying, **Python (pandas + seaborn)** for EDA, and **Power BI** for interactive dashboards.

---

## 🎯 Business Questions Answered
- What is the overall revenue, profit, and margin across all regions?
- Which region generates the highest sales and profit?
- Which product sub-categories are loss-making?
- Does giving higher discounts actually hurt profitability?
- How has sales grown year-over-year?

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|------|---------|
| SQL (SQLite) | Data querying, aggregations, window functions |
| Python (pandas, seaborn, matplotlib) | Exploratory data analysis, visualizations |
| Power BI | Interactive 3-page business dashboard |
| Power Query + DAX | Data transformation and KPI measures |

---

## 📊 Power BI Dashboard

### Page 1 — Executive Overview
- KPI Cards: Total Sales ($2.29M), Total Profit ($286K), Profit Margin (12%), Total Orders (5K)
- Year-over-year sales trend line chart
- Sales by Category (Technology leads at $0.84M)
- Region slicer for dynamic filtering

### Page 2 — Regional Analysis
- US filled map with regional color coding
- Region-wise Sales vs Profit clustered bar chart
- Summary table: Region | Sales | Profit | Profit Margin % | Orders

### Page 3 — Product Performance
- Top 10 Sub-Categories by Profit (Copiers $56K #1)
- Bottom 10 loss-making Sub-Categories (Tables -$18K worst)
- Discount vs Profit scatter plot by Sub-Category

---

## 🐍 Python EDA — Key Charts

### 1. Monthly Sales Trend
![Monthly Sales](notebooks/charts/monthly_sales.png)
> Sales show strong seasonality — peak months consistently in Q4 (Oct–Dec)

### 2. Profit by Category
![Profit by Category](notebooks/charts/profit_by_category.png)
> Technology is the most profitable category; Furniture has high sales but thin margins

### 3. Discount vs Profit
![Discount vs Profit](notebooks/charts/discount_vs_profit.png)
> Clear negative correlation — orders with discount above 40% almost always result in losses

### 4. Region Sales vs Profit
![Region Analysis](notebooks/charts/region_analysis.png)
> West leads in both sales and profit margin (15%); Central underperforms at only 8% margin

---

## 🔍 Key Findings

| Finding | Insight |
|---------|---------|
| 💰 Total Revenue | $2.29M across 5,009 orders (2014–2017) |
| 🏆 Best Region | West — highest sales ($725K) and best margin (15%) |
| ⚠️ Worst Region | Central — only 8% profit margin on $501K sales |
| 📦 Top Sub-Category | Copiers ($56K profit) — highest ROI product |
| 🔴 Biggest Loss-Maker | Tables (-$18K) — needs pricing or discount review |
| 🎯 Discount Danger | Sub-categories with discount > 40% consistently lose money |
| 📈 Growth | Sales jumped from $164K (2015) to $271K (2016) — 65% YoY growth |

---

## 💡 Business Recommendations
1. **Discontinue high discounts on Tables and Bookcases** — currently selling at a loss
2. **Invest more in Copiers and Phones** — highest profit margin sub-categories
3. **Focus sales efforts on West region** — best profit margin (15%) vs Central (8%)
4. **Cap discounts at 30%** — data shows profit turns negative beyond this threshold

---

## 📁 Repository Structure
```
ecommerce-sales-analysis/
│
├── data/
│   └── superstore.csv
├── sql/
│   └── analysis.sql
├── notebooks/
│   ├── eda_analysis.ipynb
│   └── charts/
│       ├── monthly_sales.png
│       ├── profit_by_category.png
│       ├── discount_vs_profit.png
│       └── region_analysis.png
├── dashboard/
│   ├── superstore_dashboard.pbix
│   ├── overview.png
│   ├── regional.png
│   └── products.png
└── README.md
```

---

## 🚀 How to Use
1. Clone this repository
2. **SQL**: Open `sql/analysis.sql` in DB Browser for SQLite with `data/superstore.csv`
3. **Python**: Open `notebooks/eda_analysis.ipynb` in Jupyter Notebook (requires pandas, seaborn, matplotlib)
4. **Power BI**: Open `dashboard/superstore_dashboard.pbix` in Power BI Desktop

---

## 📈 Skills Demonstrated
`SQL` `Window Functions` `CTEs` `Python` `pandas` `seaborn` `matplotlib` `Power BI` `DAX` `Data Modeling` `Power Query` `Business Analytics` `Data Visualization`

---

⭐ If you found this useful, star the repo!  
📬 Connect with me on [LinkedIn](https://www.linkedin.com/in/kirtan-patel-kp22143kp20/)
