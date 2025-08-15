# Sales Trend Analysis — Task 6

## 📌 Overview
This project analyzes **monthly revenue** and **order volume** from online sales data using MySQL.  
It also includes a **product category breakdown** and identification of the **top 3 revenue months**.

## 🗂 Dataset
- **Source:** `online_sales.csv`
- **Key Columns:** transaction_id, date, product_category, product_name, units_sold, unit_price, total_revenue, region, payment_method.

---

## 🛠 Tools & Skills
- MySQL 8.0
- MySQL Workbench
- SQL Aggregations (`SUM`, `COUNT`, `GROUP BY`)
- Date Functions (`YEAR()`, `MONTH()`)

---

## 📊 Key Queries
1. **Monthly Revenue & Order Volume**
   ```sql
   SELECT YEAR(date) AS year,
          MONTH(date) AS month,
          SUM(total_revenue) AS monthly_revenue,
          COUNT(DISTINCT transaction_id) AS order_volume
   FROM online_sales
   GROUP BY YEAR(date), MONTH(date)
   ORDER BY YEAR(date), MONTH(date);
