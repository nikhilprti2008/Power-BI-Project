# 🛒 Sales Performance Dashboard — Power BI Analytics Project

An end-to-end **Power BI** project that analyses e-commerce sales across India: revenue, profit, discounts, customers, shipping, returns and payment behaviour. It has **19 report pages**: 17 focused analysis pages (Q2–Q17), the **Overall Sales Performance Dashboard**, a **Regional Performance report** and an **Advanced Sales Storytelling Dashboard**.

**Tools:** Power BI Desktop · Data Modelling · DAX Measures · Data Visualization · Dashboard Storytelling
**File:** `Sales_Performance_DashBoard.pbix`

---

## 📸 Dashboard Preview

### Overall Sales Performance Dashboard
![Overall Sales Performance Dashboard](images/overall-sales-performance-dashboard.png)

### Regional Performance Report
![Regional Performance Report](images/regional-performance-report.png)

### Advanced Sales Storytelling Dashboard
![Advanced Sales Storytelling Dashboard](images/advanced-sales-storytelling-dashboard.png)

---

## 🎯 Objective

Give a sales team one place to answer:

- How much are we selling, and how much profit are we making?
- Which **regions, cities, categories, subcategories, channels and customer segments** drive revenue?
- How do **discounts, shipping time and returns** affect results and customer satisfaction?
- Which customers and payment methods matter most?

---

## 🗂️ Dataset

A single table (`sales_data`) of roughly **5,000 orders** from about **2,000 unique customers** (about 20K units sold), covering Indian cities in 5 regions, with order dates starting January 2024.

| Group | Fields |
|---|---|
| **Order** | Order_ID, Order_Date (year / quarter / month / day hierarchy), Quantity, Returned |
| **Customer** | Customer_ID, Segment (Consumer / Corporate / Small Business), Customer_Satisfaction |
| **Product** | Category (Technology, Office Supplies, Furniture, Home & Kitchen, Beauty), Subcategory |
| **Geography & channel** | City, Region (Central, East, North, South, West), Channel (Online / Retail Store / Marketplace), Payment_Method |
| **Financials (INR)** | Sales_INR, Discount, Discount_Amount_INR, Net_Sales_INR, Profit_INR, Shipping_Days |

**DAX measures:** `Total Sales`, `Total Profit`, `Unique Customers`, `sales target`

> *Add the dataset source and the exact row count before publishing.*

---

## 📑 Report Structure (19 pages)

| Page | Analysis | Visual used |
|---|---|---|
| **Q1** | **Overall Sales Performance Dashboard** | KPI cards vs target, treemap, donut, pie, map, bar and 100% stacked charts, 6 slicers |
| Q2 | Sales by region (sales vs net sales) | Clustered bar |
| Q3 | Sales contribution by product category | Donut |
| Q4 | Monthly sales trend | Line chart (quarter → month) |
| Q5 | Sales by customer segment | Clustered column |
| Q6 | Product subcategory performance | Treemap (category → subcategory) |
| Q7 | Online vs other sales channels | Clustered bar (sales and profit) |
| Q8 | Discount vs sales | Line and clustered column |
| Q9 | Profitability across categories | Clustered column |
| Q10 | Geographic sales distribution | Map + city slicer |
| Q11 | Payment-method preference | Donut + table + card |
| Q12 | Shipping duration vs customer satisfaction | Scatter plot + slicer |
| Q13 | Returned orders by category | 100% stacked column |
| Q14 | Customer satisfaction by category | 100% stacked bar + slicer |
| Q15 | Detailed order performance report | Order-level table with conditional formatting |
| Q16 | Product × region performance matrix | Matrix (sales, profit, net sales) |
| Q17 | Customer-level purchasing patterns | Bar chart (top customers) |
| **19** | **Regional Performance Report** | Map, city × category matrix, order table, bar chart, region slicer |
| **20** | **Advanced Sales Storytelling Dashboard** | 9 KPI cards, area trend, map, treemap, matrix, city / subcategory / channel slicers |

**In total:** about **50 charts, cards and tables** plus **13 slicers**, on a custom blue-themed layout with icons, backgrounds and an insights text box on most pages.

---

## 🔑 Key Insights

| Area | Finding |
|---|---|
| **Overall** | Total sales **₹2.68 crore (₹26.79M)**; net sales ₹2.38 crore; profit **₹89.9 lakh** (about **33.6% of sales**) |
| **Region** | **South** (₹6.2M) and **West** (₹6.1M) lead, North follows (₹5.6M); East and Central are the lowest (₹4.5M and ₹4.4M) |
| **Category** | **Technology** has the highest sales (₹7.3M, 27.25%); **Office Supplies** earns the highest profit (₹2.3M); **Beauty** is the lowest in sales (₹3.2M) |
| **Subcategory** | **Laptops** are the top seller, followed by Monitors, Accessories and Phones |
| **Channel** | **Online** dominates with about ₹15.2M in sales and about ₹5.1M in profit |
| **Segment** | **Consumer** leads (₹14.7M), then Corporate (₹7M) and Small Business (₹5.1M) |
| **Payments** | **UPI** is the top method (36.17%), then Credit Card (24.57%) and Debit Card (16.38%); Cash on Delivery is the lowest (8.32%) |
| **Seasonality** | Sales peak in **March** (about ₹3.56M), dip in **April** (about ₹3.16M), then recover steadily |
| **Discounts** | **0% discount** gives the highest sales; sales and net sales fall as discounts go above 10% |
| **Shipping** | **3-day delivery** has the highest satisfaction (about 3.63); satisfaction drops after 5 days (about 3.06 at 8 days) |
| **Returns** | Return rates are lowest for Office Supplies and Furniture (about 6%) and highest for Beauty (about 9%) |
| **Customers** | Top customer is **CUST10182** (about ₹92K in sales) |

---

## ✨ Features

- **Interactive filtering** by Region, Category, Segment, Channel, Payment Method, Return status, City and Subcategory.
- **KPI cards with goal tracking:** total sales against a target, with percentage variance.
- **Geographic analysis** with maps of cities coloured by region and sized by sales, with profit in the tooltip.
- **Time-series analysis** using the date hierarchy (year → quarter → month → day).
- **Operational metrics:** discount impact, shipping days, customer satisfaction and return rates.
- **Detail on demand:** an order-level table with conditional formatting, and matrices by city, category and region.
- **Navigation:** action buttons and a "Select the following options" guide on the dashboards.
- **Data storytelling:** each page has a short written takeaway.

---

## 🛠️ How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Open `Sales_Performance_DashBoard.pbix`.
3. Start on **Q1** (overview), then use the page tabs, or go to the last two pages for the storytelling views.

---

## 📈 Skills Demonstrated

`Power BI` · `DAX Measures` · `Data Modelling` · `Date Hierarchies` · `KPI & Target Tracking` · `Geospatial (Map) Visuals` · `Interactive Dashboards` · `Slicers & Filters` · `Matrix / Conditional Formatting` · `Sales & Profitability Analysis` · `Customer Analytics` · `Data Storytelling`

---

## 📝 CV / Resume Bullets (copy-paste)

**Project line**
> **Sales Performance Dashboard** | Power BI, DAX
> Built a 19-page interactive Power BI report analysing about 5,000 orders (₹2.68 crore in sales, ₹89.9 lakh in profit) across regions, categories, channels, customer segments and payment methods.

**Bullet options (pick 3–4)**
- Wrote DAX measures (Total Sales, Total Profit, Unique Customers, Sales Target) to drive KPI cards, goal-variance indicators and cross-filtered dashboards.
- Designed an overview dashboard, a regional report and a storytelling dashboard with maps, treemaps, matrices, and 13 slicers for self-service exploration.
- Found that Technology leads sales (27%) while Office Supplies leads profit, that the Online channel brings in about 57% of sales (₹15.2M of ₹26.79M), and that UPI is the top payment method (36%).
- Showed that 3-day delivery maximises customer satisfaction and that sales fall once discounts pass 10%.
- Used the date hierarchy to find a March peak and an April dip, and added insight text boxes on every page so non-technical users can read the results.

---

## 👤 Author

**Nikhil Prajapati** — B.Tech, Quantum University, Roorkee
