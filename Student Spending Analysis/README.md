# 💰 Student Financial Spending — Power BI Analytics Project

An end-to-end **Power BI** project that analyses how college students earn, receive aid and spend money. It turns one student-level dataset into a 20-page interactive report: 17 analysis questions (Q1–Q18), a **Student Financial Health Dashboard** and a **Student Spending Intelligence** dashboard.

**Tools:** Power BI Desktop · Data Modelling · Data Visualization · KPI Design · Dashboard Storytelling
**File:** `Student_Financial_Spending.pbix`

---

## 📸 Dashboard Preview

### Student Financial Health Dashboard
![Student Financial Health Dashboard](images/student-financial-health-dashboard.png)

### Student Spending Intelligence
![Student Spending Intelligence](images/student-spending-intelligence.png)

---

## 🎯 Objective

Answer practical questions about student finances:

- Where does a student's money go, and which categories dominate?
- How do income, financial aid and spending differ by **academic year, subject, gender and payment method**?
- Does higher income lead to higher technology or food spending?
- Is spending "healthy" relative to income and a target benchmark?

---

## 🗂️ Dataset

A single table (`Sheet1`) with one row per student.

| Group | Fields |
|---|---|
| **Demographics** | Age, Gender, Year in School, Subject |
| **Income & support** | Monthly Income, Financial Aid |
| **Expense categories** | Tuition, Housing, Food, Transportation, Books & Supplies, Entertainment, Personal Care, Technology, Health & Wellness, Miscellaneous |
| **Behaviour** | Preferred Payment Method |
| **Derived / benchmark** | `total_Spending` (sum of expense categories), `target` (benchmark used by KPI cards and gauges) |

> *Add the dataset source (e.g. Kaggle link) and row count here before publishing.*

---

## 📑 Report Structure (20 pages)

| Page | Analysis | Visual used |
|---|---|---|
| Q1 | Student distribution by academic year | Clustered column |
| Q2 | Subject-wise student distribution | Bar chart |
| Q3 | Payment-method preference | Donut |
| Q4 | Monthly income by subject | Column |
| Q5 | Financial aid by academic year | Column |
| Q6 | Spending pattern across 9 expense categories | Clustered column |
| Q7 | Expense distribution | Treemap, plus gauge, KPI and card visual |
| Q8 | Income vs technology spending (by age) | Scatter plot |
| Q9 | Income vs food spending (by gender) | Scatter plot |
| Q10 | Interactive student analysis | Slicers + linked column, donut and line charts |
| Q11 | Academic-year spending analysis | Clustered bar |
| Q12 | Gender-wise spending by year | Matrix (conditional formatting) |
| Q13 | Student financial profile | Slicer, column, pie, KPI |
| Q14 | Payment-method analysis | Clustered column + slicer |
| Q15 | Tuition analysis by subject | Bar chart |
| Q16 | Detailed spending breakdown by year | Matrix |
| Q17/18 | Income by gender · aid by subject | Waterfall, funnel, stacked area |
| **Q19** | **Student Financial Health Dashboard** | 5 KPI cards, gauge, donut, column, bar, line, slicers, key-points box |
| **Q20** | **Student Spending Intelligence** (hero page) | KPIs, donut, treemap, gauge, funnel, line, column, 4 slicers, key-insights box |

Overall: **80 visuals** across **20 report pages**, covering 18 visual types.

---

## 🔑 Key Insights

- **Housing is the largest expense**, about **65.5%** of spending across the Housing, Food and Health & Wellness categories shown, followed by **Food (23.7%)** and **Health & Wellness (10.75%)**.
- **Housing and tuition** are the biggest cost drivers; food spending stays comparatively low.
- Total spending comes to about **63% of income**.
- **Financial aid is highest for Biology students (113K) and lowest for Psychology (91K).**
- **Monthly income stays relatively flat** from first to fourth year.
- **Computer Science** students show the highest average spending.

---

## ✨ Features

- **Interactive filtering** by Year in School, Gender, Subject and Preferred Payment Method; every visual on the page responds.
- **KPI cards with goal tracking:** income, food, housing, tuition and financial aid are compared against a target, with percentage variance.
- **Gauge visuals** for income and financial aid against a goal.
- **Correlation analysis** with scatter plots (income vs technology and food spending).
- **Drill-down matrices** with conditional formatting for fast comparison across gender and academic year.
- **Data storytelling:** each page has a plain-English explanation box, and the dashboards close with "Key Points / Key Insights".
- **Custom design:** *Frontier* theme, custom backgrounds and a consistent colour palette.

---

## 🛠️ How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Open `Student_Financial_Spending.pbix`.
3. Use the page tabs at the bottom to move between questions, or start at **Q19** and **Q20**.

---

## 📈 Skills Demonstrated

`Power BI` · `Data Modelling` · `Data Cleaning` · `KPI & Goal Tracking` · `Interactive Dashboards` · `Slicers & Filters` · `Matrix / Conditional Formatting` · `Exploratory Data Analysis` · `Data Storytelling` · `Business Insight Generation`

---


**Project line**
> **Student Financial Spending Dashboard** | Power BI
> Built a 20-page interactive Power BI report with 80 visuals analysing student income, financial aid and spending across year, subject, gender and payment method.


- Designed two executive dashboards (*Financial Health* and *Spending Intelligence*) with goal-based KPI cards, gauges, funnels, treemaps and four cross-filtering slicers.
- Answered 17 business questions with distribution, comparison, correlation (scatter) and breakdown (matrix, waterfall) analysis.
- Found that housing is about 65% of tracked spending, that overall spending is about 63% of income, and that financial aid varies from 91K (Psychology) to 113K (Biology).
- Added insight text boxes and conditional formatting so non-technical users can read the dashboards without help.

---

## 👤 Author

**Nikhil Prajapati** — B.Tech, Quantum University, Roorkee
