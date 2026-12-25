# Amazon India Sales Dashboard

## Project Overview
This project presents an interactive Amazon India Sales Dashboard built using Microsoft Power BI. It analyzes sales, profit, products, order status, payment methods, fulfillment methods, and geographic performance.

The dashboard helps understand business performance, identify sales trends, evaluate product and category performance, and monitor returns and cancellations.

## Dataset
- **Dataset:** Amazon Sales Data India
- **Records:** 10,000 orders
- **Date Range:** 1 January 2024 – 30 August 2026
- **Categories:** 5
- **Products:** 25
- **States:** 10
- **Payment Methods:** 5
- **Fulfillment Methods:** 3

The original dataset is included in the `data/` folder.

## Tools Used
- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)

## Data Preparation
The dataset was imported into Power BI for analysis. The dashboard uses fields relating to order dates, categories, products, quantities, sales, profit, payment methods, fulfillment, order status, and shipping states.

## Key Performance Indicators (KPIs)
- **Total Sales:** Sum of total sales in INR.
- **Total Profit:** Sum of profit in INR.
- **Profit Margin (%):** Total Profit / Total Sales × 100.
- **Total Orders:** Count of unique Order IDs.
- **Average Order Value (AOV):** Total Sales / Total Orders.
- **Units Sold:** Sum of quantity.
- **Return Rate (%):** Returned Orders / Total Orders × 100.
- **Cancellation Rate (%):** Cancelled Orders / Total Orders × 100.

## Dashboard Pages

### Page 1 – Sales Overview and Order Performance
- Total Sales, Total Profit, Profit Margin, and Total Orders.
- Category-wise Returns and Cancellations.
- Sales and Profit by Fulfillment Method.
- Top 10 Products by Sales.
- Order Status Distribution.
- Orders by Fulfillment Method.

### Page 2 – Sales Analysis and Business Performance
- Return Rate, Cancellation Rate, Average Order Value, and Units Sold.
- Monthly Sales and Profit Trend.
- Sales and Profit by Payment Method.
- Category-wise Sales and Profit.
- State-wise Sales, Profit, and Orders.

Both pages include interactive slicers to explore the data by relevant categories, states, order dates, order status, fulfillment, and payment methods.

## Key Findings
The following findings are calculated from the complete original dataset:

1. **Overall Performance:** Total sales were ₹155.79 million, with a total profit of ₹33.17 million and an overall profit margin of approximately 21.29%.

2. **Category Performance:** Electronics & Mobiles was the highest-performing category, generating approximately ₹123.57 million in sales.

3. **Geographic Performance:** Maharashtra recorded the highest sales among the listed states, at approximately ₹29.55 million.

4. **Payment Performance:** UPI was the leading payment method, contributing approximately ₹78.52 million in sales.

5. **Order Status:** The dataset contains 8,147 delivered orders, 868 shipped orders, 485 returned orders, and 500 cancelled orders.

## Business Recommendations
1. Focus on maintaining and improving the performance of high-revenue categories, especially Electronics & Mobiles, while identifying opportunities to grow other categories.

2. Monitor returned and cancelled orders to identify possible causes and improve the overall order experience.

3. Continue supporting popular payment options such as UPI and evaluate fulfillment performance to improve operational efficiency.

## How to Use the Dashboard
1. Open `dashboard/Amazon_India_Dashboard.pbix` using Power BI Desktop.
2. Use the slicers to filter the dashboard.
3. Explore both dashboard pages to analyze sales, profit, products, order status, payment methods, fulfillment, and geographic performance.

## Project Files
- `data/` – Original dataset.
- `dashboard/` – Power BI dashboard file.
- `screenshots/` – Dashboard screenshots and exported PDF.

## Limitations
The analysis is based on the supplied dataset and its available fields. Findings represent the data provided and may not reflect Amazon's actual company-wide performance.

---

**Project:** Amazon India Sales Dashboard  
**Tool:** Microsoft Power BI Desktop
