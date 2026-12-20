# Lotus Retail Sales Dashboard

![Lotus Retail Dashboard](<Lotus Retail Dataset/Png Pic/Screenshot 2026-11-27 064056.png>)

An end-to-end Power BI project analysing retail sales performance from **2022 to 2024**. The dashboard combines sales, customer, employee, product, store and return data to support data-driven business decisions.

## Key results

- **45.35M EGP** revenue over three years
- **9.70M EGP** profit, approximately **21%** profit margin
- More than **12K orders** across **15 stores** and **216 employees**
- Greater Cairo generated the highest revenue
- Bronze customers were the largest loyalty segment (**51%**)
- October was the strongest month; Q3 was the strongest quarter
- Main return reasons: wrong item delivered, defective product, duplicate orders, changed mind, size and quality issues

## Business questions

- How are revenue, profit, cost and orders trending?
- Which cities, regions and stores perform best?
- How do customers behave by age, gender and loyalty segment?
- Why are products returned, and how can returns be reduced?
- Which employees and payment methods perform best?

## Dashboard pages

1. **Overview** — revenue, profit, cost, orders, top cities, regional performance and age-wise orders
2. **Yearly Sales Analysis** — best/worst month, monthly and quarterly trends, payment methods and store performance
3. **Customer & Return Analysis** — loyalty segments, return reasons and status, payment preferences and top sellers

![Customer and Return Analysis](<Lotus Retail Dataset/Png Pic/Screenshot 2026-11-27 064153.png>)

## Data model

Galaxy schema with dimension tables (Customers, Products, Stores, Employees, Date, Loyalty) and fact tables (Sales, Order Details, Returns), connected through an order bridge table for order-level analysis.

## Tools

Microsoft Power BI · Power Query · DAX · Data Modelling · Business Intelligence

## Files in this repository

- `Lotus Retail Dataset/Lotus Power Bi Project.pbix` — Power BI report
- `Lotus Retail Dataset/*.csv` — dimension and fact tables
- `Lotus Retail Dataset/Png Pic/` — dashboard screenshots

## Recommendations

- Reduce wrong-item and duplicate-order returns with order checks before dispatch
- Grow Bronze customers into Silver/Gold with targeted loyalty offers
- Plan stock and staffing for the October/Q3 peak

---

**Muhammad Sajjad Khurram** · Junior Data Analyst
[LinkedIn](https://www.linkedin.com/in/muhammad-sajjad-khurram-data-analyst) · [Kaggle](https://www.kaggle.com/khurramtheanalyst92)
