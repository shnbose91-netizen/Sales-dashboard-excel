# 📊 Sales Analysis Dashboard (2010–2017) — Excel

> **"Raw sales data tells you what happened. This dashboard tells you why it matters."**

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Regions](https://img.shields.io/badge/Coverage-All%20Regions-orange?style=for-the-badge)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Dashboard Highlights](#-dashboard-highlights)
- [Key Findings & Analysis](#-key-findings--analysis)
- [Key Insights Summary](#-key-insights-summary)
- [Dashboard Preview](#-dashboard-preview)
- [Tools & Techniques Used](#-tools--techniques-used)
- [How to Use](#-how-to-use)
- [Key Takeaway](#-key-takeaway)

---

## 🧭 Project Overview

This project is an **interactive Sales Analysis Dashboard** built entirely in **Microsoft Excel**, covering global sales performance across all regions from **2010 to 2017**. The dashboard consolidates multi-dimensional sales data — spanning item types, regions, sales channels, revenue, profit, and order volume — into a single, intuitive reporting interface designed for leadership and business stakeholders.

The objective was not simply to display numbers, but to **surface the story behind the numbers** — identifying which products drive revenue, which regions are growing, how profitability is trending over time, and where the business should focus its commercial energy going forward.

This project demonstrates end-to-end Excel analytics capability: from raw data ingestion and transformation using **Power Query**, to KPI modelling with **Pivot Tables and DAX**, to the final interactive dashboard with **slicers, dynamic charts, and visual storytelling**.

---

## 🔴 Business Problem

In a multi-region, multi-category retail business operating across 7+ years and thousands of transactions, leadership faces a fundamental challenge: **too much data, too little clarity**. Monthly sales reports in raw tabular form make it difficult to answer even the most basic strategic questions quickly:

- Which product categories are driving the most revenue?
- Are we growing or declining — and in which regions?
- Is our profitability improving over time or eroding?
- How are online and offline channels performing relative to each other?
- Which markets and products deserve more investment?

Without a consolidated, visual reporting layer, decision-makers are forced to manually sift through data — a process that is slow, error-prone, and rarely forward-looking.

This dashboard was built to solve exactly that problem: **a single-screen command centre** that answers all of the above questions instantly, with the ability to filter by time period, item type, region, and sales channel.

| Metric | Value |
|---|---|
| **Total Revenue** | ₹66.29 Cr |
| **Total Orders** | 5,000 |
| **Total Profit** | ₹19.63 Cr |
| **Average Order Value (AOV)** | ₹1,32,570 |
| **Overall Profitability** | 30% |
| **Period Covered** | 2010 – 2017 |
| **Regions Covered** | All Global Regions |

---

## 📊 Dashboard Highlights

The dashboard is structured across seven analytical panels, each targeting a distinct business question:

| Panel | What It Answers |
|---|---|
| **KPI Banner** | Instant snapshot of revenue, orders, profit, AOV and profitability |
| **Revenue & Profit Trends (2010–2017)** | Year-on-year performance trajectory — where is the business heading? |
| **Top 5 Item Demand by Year** | Which product categories are driving volume and growing over time? |
| **Top 4 Regional Revenue Trend** | How are key geographies performing and diverging from each other? |
| **Top 5 Items by Revenue** | Which categories generate the most revenue — and by how much? |
| **Top 5 Countries by Revenue** | Which individual markets are the highest contributors globally? |
| **Sales Channel Split** | How balanced is the business between online and offline channels? |

**Interactive Controls:**
- **Item Type Slicer** — filter by Baby Food, Beverages, Cereal, Clothes, Cosmetics, Fruits, Household, Meat, Office Supplies, Personal Care, Snacks, Vegetables
- **Region Slicer** — filter by Asia, Australia & Oceania, Central America & Caribbean, Europe, Middle East & North Africa, North America, Sub-Saharan Africa
- **Sales Channel Slicer** — toggle between Offline and Online
- **Clean Date Timeline** — filter across any custom date range from 2010 to 2017

---

## 🔍 Key Findings & Analysis

---

### 1. 📈 Revenue Peaked in 2015 — Then Declined

The Revenue & Profit Trends chart reveals a clear growth trajectory from 2010 (₹8.2 Cr) through to a peak in **2015 (₹9.8 Cr)**, followed by a decline to ₹8.6 Cr in 2016 and further to ₹4.7 Cr by 2017.

This is a significant signal. The sharp drop post-2015 warrants investigation — it could reflect market saturation, increased competition, supply chain issues, or a shift in consumer demand. Profit follows a broadly similar trajectory, though the margin compression in later years suggests costs may not have been scaled down in line with falling revenue.

> **Strategic implication:** The post-2015 revenue decline is the most urgent business question the data raises. Understanding its root cause is critical before making any investment or expansion decisions.

---

### 2. 🏠 Household Items Generated the Highest Revenue

Across all item categories, **Household items** lead with ₹14.0 Cr in total revenue, followed by **Office Supplies (₹13.7 Cr)**, **Cosmetics (₹9.4 Cr)**, **Meat (₹8.0 Cr)**, and **Baby Food (₹5.8 Cr)**.

This tells a clear story about where customer spend is concentrated. Household and Office Supplies together account for a disproportionate share of total revenue — making them the anchor categories for commercial strategy, pricing decisions, and inventory prioritisation.

> **Strategic implication:** Protecting and growing the Household and Office Supplies categories should be the primary revenue defence. These are not commodity lines — they are the business's commercial backbone.

---

### 3. 🌏 Asia Contributed the Highest Regional Growth

The Top 4 Regional Revenue Trend chart shows **Asia** as the standout growth region across the 2010–2017 period, with the steepest upward trajectory and the highest peak revenue among all regions tracked. Europe and Middle East & North Africa show moderate and volatile trends, while Sub-Saharan Africa trails significantly.

> **Strategic implication:** Asia is clearly the business's highest-growth geography. Disproportionate investment in Asian market expansion, distribution, and localisation would deliver the highest return on commercial effort.

---

### 4. 🌍 Rwanda is the Top Country by Revenue

Among all individual markets, **Rwanda** leads as the top country by revenue, followed by **Myanmar, South Korea, Ghana,** and **Niger**. This is a striking finding — the top revenue-generating markets are predominantly emerging economies, suggesting the business has found strong product-market fit in developing world retail contexts.

> **Strategic implication:** The business's strongest individual markets are in Africa and Southeast Asia. Growth strategy should double down on these geographies rather than defaulting to traditional Western market priorities.

---

### 5. 💻 Online and Offline Sales Are Nearly Balanced

The Sales Channel Split donut chart shows online and offline channels contributing nearly equally to total sales — approximately **51% Offline vs 49% Online**. This is a remarkably balanced channel split for a business of this scale and suggests a mature omnichannel presence.

> **Strategic implication:** Neither channel dominates, which is both a strength and a risk. The business should monitor whether online is growing as a share of channel mix over time — if it is, offline infrastructure investment should be calibrated accordingly.

---

### 6. 📦 Top 5 Item Demand Shows Consistent Leaders

The Top 5 Item Demand by Year stacked bar chart shows **Household, Meat, Cosmetics, Office Supplies, and Baby Food** consistently appearing as the top volume categories across all years, with Household maintaining a dominant position throughout the period.

> **Strategic implication:** Demand concentration in these five categories means supply chain reliability, pricing strategy, and procurement efficiency for these items are disproportionately important to overall business performance.

---

## 💡 Key Insights Summary

| # | Insight | Implication |
|---|---|---|
| 1 | Revenue peaked in 2015 at ₹9.8 Cr then declined | Investigate post-2015 drivers urgently |
| 2 | Household items generated highest revenue (₹14 Cr) | Protect and grow anchor categories |
| 3 | Asia contributed highest regional growth | Prioritise Asian market investment |
| 4 | Rwanda is the #1 country by revenue | Double down on emerging market presence |
| 5 | Online and offline sales are nearly balanced | Monitor channel mix shift over time |
| 6 | Top 5 items are consistent across all years | Focus supply chain on core categories |

## 🖼️ Dashboard Preview

### 📌 Full Period View — All Regions (2010–2017)

> *Complete dataset view showing overall revenue of ₹66.29 Cr across 5,000 orders with 30% profitability. All slicers cleared to show global performance across the entire 8-year period.*

<img width="573" height="298" alt="dashboard_full_view" src="https://github.com/user-attachments/assets/0b1d6a1a-ffe1-4e4e-af14-e07f87b0427d" />


---

### 🔍 Drilldown View — Filtered to 2015–2017

> *Timeline filtered to the last 3 years (2015–2017), revealing revenue of ₹23.10 Cr across 1,712 orders. This view clearly captures the post-peak decline trend — regional revenues are falling across all 4 tracked geographies, and the top country rankings shift with South Korea emerging as the #1 market in this window.*

<img width="571" height="286" alt="dashboard_2015_2017" src="https://github.com/user-attachments/assets/4f93abc1-ee2b-4600-aa78-cb825e657a3e" />


> 💡 **These two screenshots together demonstrate the full interactivity of the dashboard** — the same layout, slicers, and charts dynamically update based on the selected filters, enabling stakeholders to shift instantly from a strategic overview to a focused diagnostic view.

---

---

## 🛠️ Tools & Techniques Used

| Tool / Feature | Purpose |
|---|---|
| **Microsoft Excel** | End-to-end dashboard development |
| **Power Query** | Data cleaning, transformation and loading |
| **Pivot Tables** | Dynamic data aggregation and summarisation |
| **DAX / Calculated Fields** | KPI measures — Revenue, Profit, AOV, Profitability % |
| **Dynamic Charts** | Line charts, bar charts, donut chart for visual storytelling |
| **Slicers** | Interactive filtering by Item Type, Region, Sales Channel |
| **Timeline Filter** | Custom date range selection across 2010–2017 |
| **Conditional Formatting** | Visual emphasis on KPI cards and trend highlights |

---

## 🚀 How to Use

1. **Download or clone** this repository
2. Open the `.xlsx` file in **Microsoft Excel** (2016 or later recommended)
3. Enable editing and macros if prompted
4. Use the **slicers** on the left panel to filter by Item Type, Region, or Sales Channel
5. Use the **date timeline** (top right) to zoom into any specific year or period
6. All charts and KPIs update dynamically based on your filter selections

> **Tip:** Clear all slicers to return to the full dataset view (2010–2017, All Regions).

---

## 💡 Key Takeaway

> *A business spanning 7 years, 6 regions, 12 product categories, and thousands of orders cannot be managed from a spreadsheet alone. This dashboard converts that complexity into clarity — putting the right numbers in front of the right people, instantly.*

The findings from this dashboard point to a business with strong category concentration, clear geographic growth opportunities, and a worrying post-2015 revenue trend that demands strategic attention. The data is not just historical — it is a roadmap for where the business should focus next.

---

## 🤝 Connect

If you found this project useful or have feedback, feel free to connect:

- 💼 [LinkedIn](https://www.linkedin.com/in/sohini-bose-6a1599a2/)
- 📧 shnbose91@gmail.com

---

*⭐ If this project helped you, consider giving it a star on GitHub!*
