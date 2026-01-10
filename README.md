# 🍎 Apple Retail Sales SQL Project

![Apple Retail](https://github.com/najirh/Apple-Retail-Sales-SQL-Project---Analyzing-Millions-of-Sales-Rows/blob/main/Apple_Changsha_RetailTeamMembers_09012021_big.jpg.slideshow-xlarge_2x.jpg)

This project was completed as part of my **learning journey as a data analytics student** to strengthen my skills in **SQL querying, data analysis, and business problem-solving** using a large-scale retail dataset.

The analysis is performed on **1M+ rows of Apple retail sales data**, covering stores, products, sales transactions, and warranty claims across multiple countries.

---

## 📌 Project Overview

The goal of this project is to practice **advanced SQL techniques** by solving real-world business questions using a relational database.

Through this project, I focused on:
* Writing optimized SQL queries
* Working with multi-table schemas
* Performing aggregations, joins, and window functions
* Analyzing trends, growth, and correlations in data

This project is intended for **learning and portfolio purposes**.

---

## 🧩 Entity Relationship Diagram (ERD)

![ERD](https://github.com/najirh/Apple-Retail-Sales-SQL-Project---Analyzing-Millions-of-Sales-Rows/blob/main/erd.png)

---

## 📂 What’s Included

* Large-scale dataset with **1,000,000+ records**
* **5 relational tables** (sales, products, stores, categories, warranty)
* SQL queries ranging from basic to complex
* Business-oriented analytical questions
* Portfolio-ready SQL analysis

📎 Dataset and guided project reference:  
https://topmate.io/zero_analyst/1237072

---

## 🗄️ Database Schema

### stores
* store_id  
* store_name  
* city  
* country  

### category
* category_id  
* category_name  

### products
* product_id  
* product_name  
* category_id  
* launch_date  
* price  

### sales
* sale_id  
* sale_date  
* store_id  
* product_id  
* quantity  

### warranty
* claim_id  
* claim_date  
* sale_id  
* repair_status  

---

## 🎯 Project Objectives

The project is divided into questions of increasing complexity to evaluate SQL proficiency.

### Easy to Medium
* Stores per country
* Total units sold by store
* Monthly and yearly sales trends
* Warranty claim distribution
* Best-selling stores and products

### Medium to Hard
* Least-selling products by country and year
* Warranty claims within specific time windows
* High-performing months and regions
* Category-level sales analysis

### Complex
* Store-wise year-over-year growth analysis
* Probability of warranty claims per purchase
* Correlation between product price and warranty claims
* Monthly running totals using window functions

### Bonus Analysis
* Product lifecycle analysis from launch to maturity

---

## 🛠️ SQL Skills Practiced

* INNER and LEFT JOINs
* GROUP BY and aggregations
* CASE statements
* Window functions
* Date and time-based analysis
* Subqueries
* Performance-aware SQL querying

---

## 📊 Dataset Details

* Size: 1M+ rows
* Time period: Multiple years
* Geographic coverage: Multiple countries
* Domain: Retail sales and warranty analytics

---

## 🎓 Key Learnings

* Handling and querying **large datasets efficiently**
* Translating business questions into SQL logic
* Applying SQL to real-world retail use cases
* Understanding KPIs such as sales growth, warranty rates, and product performance

---

## ✅ Conclusion

This project helped me strengthen my **SQL and analytical thinking skills** by working with realistic, large-scale data.  
It serves as a strong **portfolio project** demonstrating my ability to analyze complex datasets and extract meaningful insights using SQL.

---

📌 This project is created for **educational and portfolio purposes only**.
