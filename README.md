# 📊 Customer Behavior Dashboard


## 🗂️ Project Overview

This project analyzes customer purchasing behavior across product categories, demographics, and subscription types. The goal is to surface actionable business insights through a clean, interactive dashboard.

The pipeline covers three stages:

| Stage | Tool | Description |
|-------|------|-------------|
| 1️⃣ Data Analysis | Python · pandas | Load, clean, and explore the raw dataset |
| 2️⃣ Data Storage | MySQL | Store structured data and run aggregation queries |
| 3️⃣ Visualisation | Power BI | Build an interactive dashboard with slicers and charts |

---

## 🔍 Key Insights from the Dashboard

- **3,900** total customers analyzed
- **$59.76** average purchase amount
- **3.75 / 5** average customer rating
- **73%** of customers are active subscribers
- **Clothing** is the top-performing category by both revenue and sales volume
- **Adults** dominate the customer base — Kids represent a small but growing segment

---

## 🛠️ Tech Stack

- **Python 3.x** — Data loading, cleaning, and EDA
  - `pandas` — Data manipulation
  - `numpy` — Numerical operations
  - `matplotlib` / `seaborn` — Exploratory visualizations
- **MySQL** — Relational database for structured storage and SQL aggregations
- **Microsoft Power BI** — Interactive dashboard with filters and charts
- **ReportLab** — PDF report generation

---

## 📈 Dashboard Features

- 🔘 **Slicers** — Filter by Subscription Status, Gender, Category, and Shipping Type
- 🍩 **Donut Chart** — Subscription status split (Yes / No)
- 📊 **Bar Charts** — Revenue and sales count by Category and Age Group
- 🃏 **KPI Cards** — Total customers, average purchase amount, average rating

---

## 📄 Report

A full PDF report summarizing the methodology and insights is available in the `/report` folder.
