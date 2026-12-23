# Amazon India Sales Dashboard

**Student:** Bhagyashree S. Patil  
**Tool Used:** Microsoft Excel  
**Project Type:** Sales Data Analysis and Business Intelligence Dashboard

## 1. Project Overview

The Amazon India Sales Dashboard is an interactive Excel-based dashboard developed to analyze sales performance and business operations.

The project provides insights into total sales, net sales, profit, product performance, order status, payment methods, fulfilment methods, and state-wise sales.

The main objective is to help business managers understand sales trends, identify business challenges, and make better data-driven decisions through visual reports and key performance indicators (KPIs).

## 2. Dataset Description

The dataset contains the following information:

- **Total Records:** 10,000 rows
- **Total Columns:** 13
- **Date Range:** 1 January 2024 – 30 August 2026
- **Product Categories:** 5
- **Products:** 25
- **States:** 10

The dataset includes sales transactions, product details, quantity, pricing, discounts, profit, payment methods, order status, and fulfilment information.

## 3. Data Cleaning and Preparation

Before creating the dashboard, the dataset was checked and prepared for analysis.

The following activities were performed:

- Checked missing values and duplicate records. No missing values or duplicate rows were found.
- Verified that Total_Sales_INR matches Quantity × Unit Price × (1 − Discount), within rounding.
- Created additional fields such as Year, Month_Year, and Net_Sales_INR.
- Kept returned and cancelled orders in Total Sales and Total Orders.
- Excluded returned and cancelled sales from Net Sales.
- Used the existing profit values from the dataset.

**Note:** Order_Date was stored as text in YYYY-MM-DD format and was kept unchanged.

## 4. Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

| KPI                 | Description                                         |
| ------------------- | --------------------------------------------------- |
| Total Sales         | Total sales value of all orders                     |
| Net Sales           | Sales after deducting returned and cancelled orders |
| Lost Sales          | Value of returned and cancelled orders              |
| Total Profit        | Total profit generated                              |
| Profit Margin       | Total Profit divided by Net Sales                   |
| Total Orders        | Total number of orders                              |
| Units Sold          | Total quantity of products ordered                  |
| Average Order Value | Total Sales divided by Total Orders                 |
| Return Rate         | Returned orders divided by Total Orders             |
| Cancellation Rate   | Cancelled orders divided by Total Orders            |

## 5. Dashboard Preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

The dashboard provides interactive filters and visual charts to understand business performance across different dimensions.

## 6. Key Findings and Insights

Based on the dashboard analysis, the following findings were identified:

1. **Category Performance:** Electronics & Mobiles contributes 79.3% of total sales, making it the largest revenue-generating category.

2. **Sales Growth:** Sales increased by 7.5% and profit increased by 9.6% in January–August 2026 compared with the same period in 2025.

3. **Lost Sales:** Returns (485 orders) and cancellations (500 orders) account for approximately ₹1.56 crore in lost sales, representing around 10% of total sales.

4. **State-wise Performance:** Maharashtra (19.0%), Karnataka (15.7%), and Delhi (14.4%) together contribute approximately 49% of total sales.

5. **Payment Method:** UPI is the leading payment method, contributing 50.4% of total sales.

6. **Fulfilment Performance:** Amazon FBA contributes approximately 69% of total sales.

## 7. Business Recommendations

Based on the findings, the following recommendations can help improve business performance:

1. **Expand Product Categories:** Reduce dependency on Electronics & Mobiles by promoting Home & Kitchen products through discounts, product bundles, and special offers.

2. **Reduce Returns and Cancellations:** Improve product descriptions and packaging for Electronics. Provide accurate size guides for Apparel and maintain proper inventory records to reduce cancellations.

3. **Improve Customer Experience:** Collect and analyze return reasons to understand customer problems and take corrective actions.

4. **Expand State-wise Sales:** Focus on smaller markets such as Kerala and Rajasthan through targeted marketing campaigns and regional offers.

5. **Strengthen Payment Options:** Continue supporting UPI while maintaining other payment methods to provide customers with convenient payment choices.

## 8. How to Use the Dashboard

The dashboard contains interactive drop-down filters.

Users can select:

- Year
- Product Category
- State
- Payment Method
- Fulfilment Method

After selecting the filters, the KPI cards and charts update to display the selected information.

**Note:** The monthly sales trend chart ignores the Year filter.

## 9. Tools and Technologies Used

- Microsoft Excel
- Excel Formulas
- Data Cleaning and Preparation
- Pivot Tables and Charts
- Interactive Drop-down Filters
- Data Visualization
- Business Intelligence and Sales Analysis

## 10. Project Limitations

- The dashboard uses drop-down filters instead of Excel slicers.
- The dataset does not contain customer-level information or detailed product cost breakdowns.
- Return reasons are not available in the dataset.
- The year 2026 includes data only from January to August.

## 11. Conclusion

The Amazon India Sales Dashboard converts raw sales data into meaningful business insights using Microsoft Excel.

It helps identify top-performing product categories, understand sales trends, evaluate profitability, and analyze order-related losses.

This project demonstrates how data analysis and visualization can support business decision-making and help organizations identify opportunities for improvement.
