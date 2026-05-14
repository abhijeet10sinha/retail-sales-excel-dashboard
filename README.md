# Retail Sales Performance Dashboard

## Project Overview

This is an end-to-end Excel dashboard project built using the Superstore sales dataset. The goal of this project is to analyze sales, profit, product performance, regional performance, and customer segments through an interactive Excel dashboard.

The project includes data cleaning, calculated columns, Pivot Tables, Pivot Charts, slicers, KPI cards, and business insights.

---

## Objective

The main objective of this project is to help business users monitor retail sales performance and identify key revenue and profit drivers.

This dashboard answers questions such as:

- What are the total sales, profit, quantity sold, and total orders?
- Which product category generates the highest sales?
- Which region contributes the most profit?
- Which customer segment performs best?
- What are the monthly sales trends?
- Which products generate the highest revenue?
- Which sub-categories are causing losses?

---

## Tools Used

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- Excel Tables
- Formulas
- Conditional Formatting
- Data Cleaning

---

## Dataset

The project uses the Superstore sales dataset.

The dataset contains order-level retail sales information such as:

- Order ID
- Order Date
- Ship Date
- Customer Name
- Segment
- Region
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

The original workbook also includes Returns and People sheets. These sheets were retained as supporting dataset tables, but the main dashboard analysis was built using the Orders data because it contains the core sales, profit, product, customer, and regional fields required for this project.

---

## Data Cleaning and Preparation

The raw dataset was cleaned and prepared inside Excel.

Key preparation steps included:

- Converted raw data into an Excel Table
- Removed duplicate records
- Formatted date, sales, profit, quantity, and discount columns
- Created calculated columns for better analysis:
  - Order Year
  - Order Month
  - Month Number
  - Profit Margin
  - Delivery Days

---

## Dashboard Features

The dashboard includes the following components:

### KPI Cards

- Total Sales
- Total Profit
- Total Orders
- Total Quantity

### Charts

- Monthly Sales Trend
- Sales by Category
- Profit by Region
- Sales by Segment
- Top 10 Products by Sales
- Profit by Sub-Category

### Interactive Filters

The dashboard includes slicers for:

- Region
- Category
- Segment
- Order Year

These slicers allow users to filter the dashboard dynamically and analyze performance from different business perspectives.

---

## Key Insights

1. Technology generated the highest sales among all product categories, followed by Furniture and Office Supplies.

2. The West region delivered the highest profit, making it the strongest regional contributor.

3. Consumer segment contributed the highest sales compared to Corporate and Home Office segments.

4. Sales showed strong growth in the later months of the year, especially around November and December.

5. Tables and Bookcases showed negative profit, indicating loss-making sub-categories that require pricing or discount review.

6. Top-selling products were mainly high-value technology and office equipment items, showing strong revenue contribution from premium products.

7. The dashboard allows users to filter performance by Region, Category, Segment, and Order Year for interactive business analysis.

---

## Folder Structure

```text
4.Retail-Sales-Excel-Dashboard
│
├── data
│   └── Superstore.xls
│
├── dashboard
│   └── retail_sales_dashboard_final.xlsx
│
├── images
│   └── dashboard_preview.png
│
├── insights
│
└── README.md