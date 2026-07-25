# Supermarket Inventory Analysis Dashboard

## Project Overview

Effective inventory management is essential for reducing stock shortages, minimizing waste, and improving business profitability.

In this project, I analyzed a supermarket inventory dataset using **Microsoft Excel** and **Power BI** to uncover insights into inventory health, sales performance, supplier performance, and inventory risks.

The project demonstrates the complete data analysis workflow—from cleaning raw data to creating interactive dashboards that support business decision-making.

# Project Objectives

This project aimed to answer the following business questions:

- What is the overall inventory performance?
- Which products require immediate reordering?
- Which products are overstocked?
- Which products sell the fastest and the slowest?
- Which product categories generate the highest value?
- Which suppliers perform the best?
- How much inventory is at risk due to product expiry?

# Dataset

**Source:** Kaggle

The dataset contains supermarket inventory information including:

- Product ID
- Product Name
- Category
- Supplier Name
- Stock Quantity
- Reorder Level
- Unit Price
- Sales Volume
- Inventory Turnover Rate
- Inventory Status
- Date Received
- Expiration Date

# Data Cleaning

The dataset was cleaned using Microsoft Excel.

Cleaning activities included:

- Standardizing date formats
- Checking for missing values
- Reviewing duplicate records
- Correcting inconsistent data
- Creating calculated columns:
  - Inventory Value
  - Needs Reorder
  - Overstock Status
  - Sales Performance
  - Expiry Status

# Tools Used

- Microsoft Excel
- Power BI
- DAX


# Dashboard Overview

## Dashboard 1 – Executive Summary
![Executive Summary](https://github.com/Vhiktoria/Supermarket-Inventory-Analysis-Dashboard/blob/main/Executive%20Summary.JPG)

### KPIs

- Total Products (**990**)
- Total Inventory Value (**$333K**)
- Average Stock Level (**56**)
- Average Inventory Turnover (**50**)

### Charts

- Sales by Category
- Inventory Value by Category
- Inventory Status Distribution

## Dashboard 2 – Inventory Health & Sales Performance
![Inventory Health & Sales Performance](https://github.com/Vhiktoria/Supermarket-Inventory-Analysis-Dashboard/blob/main/Inventory%20Health.JPG)

### KPIs

- Products Needing Reorder (**465**)
- Overstocked Products (**240**)
- Fast-Moving Products (**237**)

### Charts

- Top 5 Selling Products
- Bottom 5 Slow-Moving Products
- Top 5 Overstocked Products
- Sales Performance Distribution

## Dashboard 3 – Inventory Risk & Supplier 
![Inventory Risk & Supplier](https://github.com/Vhiktoria/Supermarket-Inventory-Analysis-Dashboard/blob/main/Inventory%20Risk.JPG)

### KPIs

- Expired Products (**383**)
- Near Expiry Products (**72**)
- Overstocked Products (**240**)

### Charts

- Overstocked Products by Category
- Top Suppliers by Average Sales
- Top Suppliers by Average Inventory Turnover
- Expiry Status Distribution

# Key Findings

### Inventory Health

- Nearly **half of the products (465)** have reached their reorder level, indicating that inventory replenishment should be prioritized to avoid stock shortages.

- **240 products** were identified as overstocked, suggesting opportunities to optimize stock levels and reduce inventory holding costs.

### Sales Performance

- **Fruits & Vegetables** generated the highest sales volume and inventory value, making it the best-performing product category.

- Bread Flour emerged as the highest-selling product, while Coconut Oil recorded the lowest sales among the bottom five products.

### Inventory Risk

- The analysis identified **383 expired products** and **72 products nearing expiry**, highlighting the importance of proactive inventory monitoring to reduce product waste and financial losses.

### Supplier Performance

- Realfire recorded the highest average supplier sales.

- Mymm achieved the highest average inventory turnover, indicating strong inventory movement.

# Recommendations

Based on the analysis, the following recommendations are proposed:

- Replenish products that have reached their reorder level.
- Reduce excess inventory in overstocked categories.
- Monitor inventory expiry regularly to minimize waste.
- Prioritize stocking of high-performing products.
- Review procurement strategies for slow-moving products.
- Continuously evaluate supplier performance to improve inventory efficiency.
