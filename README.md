# 🛒 Retail Sales Analysis (2014–2017)
> End-to-end Exploratory Data Analysis and SQL Analysis on **9,994 retail transactions**  
> using Python and SQL to uncover actionable business insights.

---

## 📌 Project Overview
This project analyzes a retail superstore dataset covering **2014–2017**.  
The goal is to identify revenue trends, seasonal patterns, regional performance gaps,  
and the impact of discounts on profitability — and deliver clear business recommendations.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy) | Data cleaning, transformation & numerical operations | 
| Matplotlib & Seaborn | Data visualization |
| SQL (SQLite) | Business queries & aggregation |
| Jupyter Notebook | Development environment |

---

## 📂 Project Structure

```
retail-sales-analysis/
├── Data/
│   └── superstore.csv
|──Images
|   └──10 images
├── Notebook/
│   └── Retail_Sales_Analysis.ipynb  ← Python EDA + SQL Analysis
└── README.md
```

---

## 🔍 Key Findings

### 💰 Executive Summary
- **Total Sales:** 22.97 Lacs | **Total Profit:** 2.86 Lacs | **Profit Margin:** 12%

### 📦 Category Performance
- **Technology** leads in both Sales (8.36L) and Profit (1.45L)
- **Furniture** has the lowest profit (0.18L) despite high sales (7.42L) — pricing review needed

### 🏷️ Sub-Category Insights
- **Top Profit Drivers:** Copiers (37.2%), Accessories (25.1%), Phones (13.5%)
- **Loss Makers:** Tables (-8.6%), Bookcases (-3.0%), Supplies (-2.5%) — discounts must stop

### 🌍 Regional Performance
- **West Region** is the top performer with 14.9% profit margin
- **South Region** earns higher profit than Central despite lower sales — better efficiency (11.9% vs 7.9%)
- **South** has the highest Average Order Value (AOV) across all regions

### 🏙️ City Insights
- **New York City** leads with 2.56 Lacs revenue and 915 orders — driven by Technology

### 👥 Customer Segments
- **Consumer:** High volume, lower efficiency (Revenue: 1.16M | Margin: 11.5%)
- **Home Office:** Lower volume, highest efficiency (Revenue: 0.43M | Margin: 14.0%)

### 📅 Seasonal Trends
- **2017** was the best year with 0.73M in sales — a 20.4% growth over 2016
- **November** is the peak month reaching 3.52 Lacs — driven by Winter season demand

### ⚠️ Discount Impact
- Discounts **above 20%** result in losses (-10% to -20% margins)
- Discounts **above 40%** cause substantial losses (-20% to -100% margins)
- **Recommendation:** Cap all discounts at 20% maximum

---

## 📊 Sample Charts
## Profit and Profit_Margin by Sub_Category
![Analysis of Profit and Profit_Margin by Sub_Category](Images/3-Profit_and_Profit_Margin_by_Sub_Category.png)
## Yearly Sales and Growth
![Analysis of Yearly Sales and Growth](Images/7B-Yearly_Sales_and_Growth.png)
## Discount Impact on Profit and and Profit_Margin
![Analysis of Discount Impact on Profit and and Profit_Margin](Images/8-Discount_Impact_on_Profit_and_Margin.png)

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/Asif-Danyal/Retail_Sales_Analysis.git
```

2. Install required libraries
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the notebook
```bash
jupyter notebook notebooks/Retail_Sales_Analysis.ipynb
```

---

## 👤 Author
**Danyal Asif** — Data Analyst  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/danyalasif-79b4a5244)
