# Sales Data Analysis using MySQL

## 📌 Project Overview

This project analyzes sales data using MySQL to find useful business insights.
The goal is to understand product performance and identify top-selling products.

## 🛠 Tools Used

* MySQL
* SQL Queries
* Dataset (Sales Data)

## 📊 Tasks Performed

* Data exploration
* Total sales calculation
* Sales by product analysis
* Identifying top selling products
* Sorting sales in descending order

## 💻 Example SQL Query

SELECT product, SUM(sales) AS total_sales
FROM sales_data
GROUP BY product
ORDER BY total_sales DESC;

## 📈 Insights

* Found the products with the highest sales
* Compared sales across different products
* Generated summarized sales data

## 📂 Files in this Repository

* sales_analysis.sql → SQL queries used for analysis
* dataset.csv → Sales dataset used for analysis

## 👤 Author

Meghraj Gautam
