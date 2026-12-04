<div align="center">

# ⚡ Zepto Retail Business Performance & Analytics

### An Excel-Based Analysis of Sales, Customer Behavior, and Store Operations

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-4B1D8F?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power_Pivot-Data_Model-0078D4?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-F2C811?style=for-the-badge&logoColor=black)

*Final portfolio project of the **Data Analyst with Excel Bootcamp (Batch 26) at DQLab***

[![Dashboard preview](images/dashboard-1-business-performance.png)](https://docs.google.com/spreadsheets/d/1zT7_uyyoj8pmo6QK4KiPQBSCvmMa7pYQ/edit?usp=sharing&ouid=113636685539586658931&rtpof=true&sd=true)

**👆 Click the dashboard to open the interactive Excel workbook**

</div>

---

## 1. 🎯 Business Understanding

**Zepto** is an Indian quick-commerce company that delivers groceries, fruits and vegetables, personal care, and electronics within minutes.

### Business Case

| # | Need | Key Questions |
|---|---|---|
| 1 | **Overall business health.** Evaluate sales and profitability by identifying revenue and profit trends and the contribution of each city and store. | Total revenue, profit, profit margin, and orders? How have sales developed over time? Which cities and stores contribute the most? |
| 2 | **Sales drivers.** Understand what drives sales: product performance, customer characteristics, and promotion effectiveness. | Which products, categories, customer segments, and promotion types contribute the most? What are the AOV and discount rate? |
| 3 | **Operational efficiency.** Make sure store operations run efficiently by monitoring delivery time, operational cost, and order completion. | How long does delivery take? Which stores and cities have the highest operational cost? How are order statuses distributed? |

---

## 2. 🗂️ Dataset

Source: **Kaggle (Zepto Retail Dataset)**, covering sales transactions, customer information, product details, store operations, payment methods, and promotional activities.

| Table | Content | Rows |
|---|---|---:|
| `t_order_transactions` | Sales transactions (fact table) | 313,479 |
| `t_customers` | Customer info and segments | 25,000 |
| `t_products` | Product, category, brand, MRP | 2,200 |
| `t_stores` | Store, city, employee count | 180 |
| `t_promotions` | Promotion type and discount % | 120 |
| `t_payments` | Payment methods | 5 |

---

## 3. 🔄 Workflow

```
Power Query (Load & Clean)  ──▶  Power Pivot (Data Model)  ──▶  DAX Measures  ──▶  Interactive Dashboard
```

| Step | What I did |
|---|---|
| **Preprocessing** | Imported CSV files with Power Query; cleaned data (promote header, handle blanks, set data types); renamed queries |
| **Modeling** | Built relationships between tables using primary and foreign keys in Power Pivot |
| **DAX Measures** | Created *Profit Margin*, *Average Order Value (AOV)*, *Discount Rate*, and *Order Delivered Rate* |

<table>
<tr>
<td align="center"><img src="images/power-query-connections.png" height="260"><br><sub>Power Query</sub></td>
<td align="center"><img src="images/data-model-power-pivot.png" height="260"><br><sub>Data Model</sub></td>
<td align="center"><img src="images/dax-measures.png" height="260"><br><sub>DAX Measures</sub></td>
</tr>
</table>

---

## 4. 📊 Interactive Dashboard

A 3-page dashboard with navigation buttons and slicers (Year, City, Category). **Click any page to download or open the workbook.**

### Business Performance
[![Business Performance](images/dashboard-1-business-performance.png)](https://docs.google.com/spreadsheets/d/1zT7_uyyoj8pmo6QK4KiPQBSCvmMa7pYQ/edit?usp=sharing&ouid=113636685539586658931&rtpof=true&sd=true)

### Sales & Customers
[![Sales & Customers](images/dashboard-2-sales-customers.png)](https://docs.google.com/spreadsheets/d/1zT7_uyyoj8pmo6QK4KiPQBSCvmMa7pYQ/edit?usp=sharing&ouid=113636685539586658931&rtpof=true&sd=true)

### Stores & Operations
[![Stores & Operations](images/dashboard-3-stores-operations.png)](https://docs.google.com/spreadsheets/d/1zT7_uyyoj8pmo6QK4KiPQBSCvmMa7pYQ/edit?usp=sharing&ouid=113636685539586658931&rtpof=true&sd=true)

---

## 5. 💡 Insights & Suggestions

### Insights

- **Thin margin, smaller than operational cost.** Of 73.59M delivered revenue, profit is only ~3.58M (**4.87%** margin), while operational cost reaches ~4.17M.
- **Stable sales, but no growth.** Monthly revenue stays between 2.4M and 2.77M from Jan 2023 to Apr 2025, with a recurring dip every **February**.
- **Concentrated contribution.** Chennai leads cities (12.41M), Beverages leads categories (15.76M), and the **Regular** segment dominates (47.33M vs Occasional 16.09M and Premium 15.81M).
- **Heavy discounting, uneven promo effectiveness.** Delivered discount rate is **13.08%** with an AOV of 252.44. **Flat** (22.51M) and **Free Delivery** (22.37M) perform best; **BOGO** is lowest (16.56M).
- **Fast and consistent operations, but failed orders remain.** Average delivery is **21 minutes** in every city and **92.99%** of orders are delivered, yet **15,821** orders were cancelled and **6,144** returned out of 313,479.

### Suggestions

- ✂️ Reduce operational cost and adjust discount levels to lift profit margin.
- 🎯 Prioritize **Flat** and **Free Delivery** promos, and re-evaluate underperforming **BOGO**.
- 📅 Prepare a dedicated campaign for **February**, which always dips.
- 🌏 Drive growth through cities and categories beyond the dominant ones.
- 🔍 Investigate the root causes of cancellations and returns (e.g., stock-outs or delays) to reduce failed orders.

---

## 6. 🧰 Skills & Tools

| Area | Skills Demonstrated |
|---|---|
| **Data Preprocessing (ETL)** | Power Query: import, cleaning, data typing, query management |
| **Data Modeling** | Power Pivot: multi-table relationships (star schema) |
| **Advanced Analysis** | DAX measures, PivotTables and PivotCharts across time, city, store, product, category, segment, and promotion |
| **Data Visualization** | KPI cards, line, column, bar, donut, and pie charts with a consistent dark-purple theme |
| **Interactivity** | Slicers and navigation buttons for multi-page dashboards |
| **Business Storytelling** | Turning data into insights and actionable recommendations |

**Tools:** Microsoft Excel · Power Query · Power Pivot · DAX · PivotTable · Slicer

---
</div>
