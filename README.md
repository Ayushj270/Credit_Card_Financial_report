# 📊 Credit Card Dashboard (Power BI + SQL + DAX)

## 🔹 Overview
This project showcases an **interactive Power BI dashboard** built on top of **PostgreSQL** with integrated **SQL queries and DAX measures**.  
The dashboard is designed to analyze **credit card customer data** and **credit card transaction reports**, providing powerful insights into revenue trends, customer behavior, and card usage patterns.  

The goal of this project is to create a **real-time, dynamic, and visually rich business intelligence solution** that helps stakeholders track KPIs and make data-driven decisions.

---

## 🔹 Features
- ✅ **Data Integration**: Imported raw data into PostgreSQL, cleaned and transformed it using **SQL queries**.  
- ✅ **Calculated Measures (DAX)**:  
  - Revenue  
  - Week Number  
  - Current Week Revenue  
  - Previous Week Revenue  
  - Week-on-Week Revenue Comparison  
- ✅ **Dashboard Visuals**:  
  - KPI Cards (Revenue, Transactions, Growth)  
  - Stacked Bar & Column Charts  
  - Line Charts (Revenue Trends)  
  - Slicers (Time, Category, Region, Card Type, Gender)  
  - Detailed Tables  

- ✅ **Multiple Dashboards**:  
  - **Credit Card Customer Report**  
  - **Credit Card Transaction Report**  
  Both dashboards are **interconnected** with unique filters and values.  

- ✅ **Real-Time Refresh**: By adding additional data via SQL queries, dashboards refresh automatically to reflect **real-time changes**.  

- ✅ **Export Functionality**: Dashboards can be exported directly into **PDF format** for reporting.  

---

## 🔹 Process Workflow
1. Analyze and clean the dataset (CSV).  
2. Import data into **PostgreSQL** using SQL queries.  
3. Create tables, run transformations (e.g., `CREATE DATABASE`, `COPY DATA`, `SELECT`).  
4. Connect PostgreSQL to **Power BI**.  
5. Build **DAX measures** for week-based and revenue-based KPIs.  
6. Develop dashboards with **cards, slicers, charts, and tables**.  
7. Add new data into PostgreSQL and refresh Power BI for **real-time analysis**.  
8. Export dashboards into PDF format for distribution.  

---

## 🔹 Categories of Credit Card Data
The reports track multiple categories:  
- 🔵 **Card Types**: Blue, Silver, Gold, Platinum  
- 🧑 **Gender**: Male, Female  
- 📆 **Time Periods**: Weekly, Monthly, Quarterly  

---

## 🔹 Tech Stack
- **Database**: PostgreSQL (SQL Queries for ETL)  
- **BI Tool**: Power BI  
- **Language**: DAX (Data Analysis Expressions)  
- **File Formats**: CSV (Input), PDF (Export)  

---

## 🔹 Outcomes
- Improved **week-over-week and quarter-based revenue tracking**.  
- Seamless integration between **SQL & Power BI**.  
- Easy-to-use, **real-time refreshed dashboards** for business decision-making.  

