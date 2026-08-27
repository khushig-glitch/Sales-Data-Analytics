# Sales Analytics Dashboard – Power BI Project

An interactive **Sales Analytics Dashboard built in Power BI** to analyze sales performance, profitability, product performance, customer behavior, promotions, and sales trends over time.

The project combines transactional sales data with **Customer, Product, and Promotion dimension tables** to create an interactive business intelligence dashboard. It uses Power BI visuals, slicers, date filters, comparative analysis, and KPI cards to provide a comprehensive view of business performance.

---

## 📊 Dashboard Overview

The dashboard provides multiple views for understanding sales and profitability across different dimensions.

### 1. Sales Performance Dashboard

Key components include:

- **Net Sales by City** – Geographic visualization of sales performance across Indian cities
- **Number of Orders** – KPI showing total order volume
- **Average Discount by Promotion Category** – Comparison of average discounts across promotions
- **Profit vs. Net Sales** – Scatter plot showing the relationship between profitability and net sales
- **Sales Trends by Period** – Time-series visualization of sales performance from 2020–2024
- **Top 5 Products by Sales** – Highest-performing products based on sales
- **Bottom 5 Products by Sales** – Lowest-performing products based on sales
- **Top 5 Products by Quantity Sold** – Products with the highest units sold
- **Bottom 5 Products by Quantity Sold** – Products with the lowest units sold
- **Top 5 Products by Profit** – Most profitable products
- **Bottom 5 Products by Profit** – Least profitable products

### Key Dashboard Metrics

The dashboard highlights:

| KPI | Value |
|---|---:|
| Number of Orders | 3.51K |
| Total Sales | ₹122M |
| Total Quantity Sold | 7.1K |
| Total Profit | ₹12.2M |

---

## 🔎 Comparative Analysis

A separate comparison view allows users to compare business performance across two selected date periods.

### Comparison Metrics

- **Total Sales**
- **Total Quantity Sold**
- **Total Profit**

Each period is controlled through an independent **date-range filter**, allowing users to compare performance between different time periods.

This enables analysis such as:

- Period-over-period sales comparison
- Changes in quantity sold
- Profitability comparison
- Identification of stronger and weaker sales periods

---

## 📋 Detailed Sales Analysis

The dashboard also includes a detailed transaction-level table with interactive filters.

### Available Filters

- Date
- Customer Name
- Product Name
- Promotion Name

### Transaction-Level Information

The detailed table includes:

- Customer ID
- Order ID
- Product ID
- Date
- Promotion ID
- Discount Percentage
- Total Discount Value
- Units Sold
- Price Per Unit
- Total Sales
- Net Sales
- Profit

This provides users with the ability to move from **high-level KPIs to individual transactions** for deeper analysis.

---

## 🗂️ Data Model

The project uses a dimensional data structure with separate tables for major business entities.

### Dimension Tables

**Dim Customers**

Contains customer-level information such as:

- Customer ID
- Customer Name
- City
- State
- Pincode
- Email ID
- Phone Number

**Dim Product**

Contains product information including:

- Product ID
- Product Name
- Product Line
- Price (INR)

**Dim Promotion**

Contains promotion information including:

- Promotion ID
- Promotion Name
- Ad Type
- Coupon Code
- Price Reduction Type

### Sales Transaction Data

The main transaction table contains sales records with fields such as:

- Date
- Customer ID
- Product ID
- Promotion ID
- Units Sold
- Price Per Unit
- Total Sales
- Discount Percentage
- Discount Value
- Net Sales
- Profit

---

## 🧮 Key Power BI Concepts Used

| Category | Concepts / Features |
|---|---|
| Data Modeling | Dimension tables and transactional sales data |
| Data Preparation | Data cleaning and transformation |
| Calculations | Sales, discounts, net sales and profit calculations |
| KPIs | Orders, Sales, Quantity Sold and Profit |
| Visualizations | Maps, bar charts, scatter plots, line charts and tables |
| Interactivity | Slicers and date-range filters |
| Comparative Analysis | Two-period date comparison |
| Ranking | Top 5 and Bottom 5 product analysis |
| Filtering | Customer, Product, Promotion and Date filters |
| Dashboard Design | Multiple analytical views and KPI reporting |

---

## 📈 Key Business Insights

The dashboard is designed to help answer questions such as:

- Which cities generate the highest net sales?
- Which products contribute the most to revenue?
- Which products have the highest and lowest profitability?
- Which products sell the highest number of units?
- Which promotion categories offer the largest discounts?
- How do sales change over time?
- How strongly are profit and net sales related?
- How does business performance differ between two selected periods?
- Which individual transactions contribute to overall sales and profit?

---

## 🛠️ Tools Used

- **Power BI Desktop** – Dashboard development and visualization
- **Power Query** – Data transformation and preparation
- **DAX** – Measures and calculated metrics
- **Microsoft Excel** – Source data and dimensional tables

---

## 📁 Repository Structure

```text
Sales-Analytics-Dashboard/
│
├── README.md
├── Sales_Analytics_Dashboard.pbix
├── sales-performance-dashboard.png
├── comparison-dashboard.png
└── transaction-details.png
```



---

## 📌 Dataset

The project uses sales transaction data combined with customer, product, and promotion information.
Downlaod Data from Drive Link[https://docs.google.com/spreadsheets/d/15yxMBk3darYy6fCZ6pClpm2dgH_P8ICY/edit?usp=sharing&ouid=101349679459356237519&rtpof=true&sd=true]
The data supports analysis across:

- Multiple Indian cities
- Customers and customer demographics
- Product categories and products
- Promotional campaigns
- Sales transactions
- Discounts
- Quantity sold
- Profitability
- Date-based sales trends

---

## 🚀 How to Use

1. Clone or download this repository.
2. Download the required dataset files from Drive Link[https://docs.google.com/spreadsheets/d/15yxMBk3darYy6fCZ6pClpm2dgH_P8ICY/edit?usp=sharing&ouid=101349679459356237519&rtpof=true&sd=true].
3. Open `Sales_Analytics_Dashboard.pbix` using **Power BI Desktop**.
4. If required, update the data-source paths in Power Query.
5. Refresh the dataset.
6. Explore the dashboard using the available filters and visualizations.
7. Use the comparison page to analyze performance across different date ranges.

---

## 📷 Dashboard Preview

### Sales Performance Dashboard

The main dashboard provides an overview of sales, orders, profitability, product performance, promotion discounts, geographic sales distribution, and sales trends.

### Comparative Analysis

The comparison dashboard allows two date periods to be selected independently and compares:

- Total Sales
- Total Quantity Sold
- Total Profit

### Transaction Details

The detailed view enables users to filter transactions by:

- Date
- Customer
- Product
- Promotion

and drill down into individual sales records.

---

## 🎯 Project Objective

The objective of this project is to build an interactive business intelligence solution that transforms raw sales transactions into **actionable insights on revenue, profitability, product performance, customer activity, promotions, and time-based trends**.

This project demonstrates practical skills in **Power BI, data modeling, data visualization, DAX, Power Query, KPI development, interactive filtering, and business analytics**.

---

## 🙋 About

This project was created as a hands-on Power BI analytics project to practice **data modeling, dashboard development, KPI analysis, product and customer segmentation, promotional analysis, comparative reporting, and interactive business intelligence visualization**.