# 💳 Credit Card Financial Dashboard

### 📊 Project Overview
This Power BI dashboard provides a comprehensive analysis of credit card operations, focusing on **Customer Segmentation** and **Transaction Trends**. It enables stakeholders to monitor Key Performance Indicators (KPIs) such as total revenue, interest earned, and delinquency rates across different demographics.

### 🛠 Tech Stack
* **Power BI:** DAX (Data Analysis Expressions), Data Modeling, Visualizations.
* **SQL:** Data extraction and transformation.
* **Data Processing:** CSV data cleaning and normalization.

### 🔍 Key Metrics & Insights
The dashboard is divided into two primary views:

#### 1. Transaction Report
* **Total Revenue:** Tracked quarterly revenue growth to identify seasonal spending behaviors.
* **Transaction Volume:** Analyzed total transaction count (TXN) to monitor network load.
* **Revenue by Category:** Breakdown of spending across Bills, Entertainment, Fuel, and Grocery.
* **Payment Methods:** Comparison of Swipe vs. Chip vs. Online transactions.

#### 2. Customer Report
* **Demographics:** Revenue analysis by Age Group, Marital Status, and Income Level.
* **Job Segmentation:** Identified high-value customer segments (Blue-collar vs. White-collar).
* **Geographic Analysis:** State-level performance metrics (TX, NY, CA, FL).

### 📈 Dashboard Highlights (DAX Logic)
This project utilizes complex DAX measures to calculate:
* `Current_Week_Revenue` = CALCULATE(SUM('Credit_Card'[Revenue]), FILTER(...))
* `WoW_Growth` (Week-over-Week Growth %)
* `YTD_Total_Trans` (Year-to-Date Transaction Volume)

### 🚀 How to Run
1.  Download the `.pbix` file from this repository.
2.  Open using **Microsoft Power BI Desktop**.
3.  Ensure the data source (`credit_card.csv`) path is updated in the Query Editor.

---
*Author: Shivam | Final Year Engineering Student & Data Analyst Aspirant*
