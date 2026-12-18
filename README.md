# 🛒 E-Commerce Sales Performance Analysis

<p align="center">
  <strong>SQL | MySQL | Business Analytics</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Database-MySQL-blue?logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-SQL-orange?logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Tool-MySQL%20Workbench-blue" />
  <img src="https://img.shields.io/badge/Project-Data%20Analytics-success" />
</p>

---

## 📌 Project Overview

**E-Commerce Sales Performance Analysis** is a SQL-based data analytics project focused on analyzing e-commerce sales, customer purchasing behavior, product performance, revenue trends, and profitability.

Using **MySQL**, this project transforms raw transactional data into meaningful business insights through data validation, SQL queries, advanced analysis, and business reporting.

🎯 **Project Goal:** Analyze business performance and generate actionable insights using SQL.

---

## 📑 Table of Contents

- [🎯 Business Objectives](#-business-objectives)
- [📂 Dataset](#-dataset)
- [🧹 Data Cleaning & Validation](#-data-cleaning--validation)
- [🛠️ Tools & Technologies](#️-tools--technologies)
- [💻 SQL Analysis](#-sql-analysis)
- [📊 Key Business Results](#-key-business-results)
- [💡 Business Insights](#-business-insights)
- [🚀 Business Recommendations](#-business-recommendations)
- [📁 Project Structure](#-project-structure)
- [⚙️ How to Run the Project](#️-how-to-run-the-project)
- [📚 SQL Concepts Covered](#-sql-concepts-covered)
- [🏁 Conclusion](#-conclusion)

---

## 🎯 Business Objectives

The project aims to answer important business questions:

| No. | Business Question |
|:---:|---|
| 01 | What is the overall revenue and profit? |
| 02 | Which product categories generate the highest revenue? |
| 03 | Which products perform best and worst? |
| 04 | How does revenue change month by month? |
| 05 | Which states generate the highest sales? |
| 06 | Who are the highest-value customers? |
| 07 | Which payment method generates the most revenue? |
| 08 | How frequently do customers purchase? |
| 09 | Which customers are at risk of being lost? |
| 10 | What are the major business opportunities? |

---

## 📂 Dataset

The project uses a synthetic e-commerce dataset representing an Indian online retail business.

### Database Tables

| Table Name | Description |
|---|---|
| `customers` | Customer details, age, gender, city and state |
| `products` | Product names, categories, brands, cost and selling prices |
| `orders` | Order dates, customer details, payment methods, discounts and status |
| `order_items` | Purchased products, quantities and unit prices |

### 📊 Dataset Statistics

| Dataset | Total Records |
|---|---:|
| Customers | 10,000 |
| Products | 1,000 |
| Orders | 50,000 |
| Order Items | 102,559 |
| **Total** | **163,559** |

---

## 🧹 Data Cleaning & Validation

Data quality checks were performed using SQL to identify inconsistencies and improve data reliability.

<details>
<summary><strong>🔍 Click to view data quality checks</strong></summary>

### Data Quality Checks

- Duplicate customer identification
- NULL value detection
- Missing value analysis
- Invalid quantity identification
- Customer and order relationship validation
- Product and order-item relationship validation
- Data consistency checks
- Record count verification

### Validation Activities

- Duplicate record identification
- NULL value handling
- Data type verification
- Referential integrity checks
- Customer and order relationship validation
- Product and order-item relationship validation

</details>

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| MySQL | Database management |
| SQL | Data cleaning and analysis |
| MySQL Workbench | SQL query execution |
| Git | Version control |
| GitHub | Project documentation and hosting |

---

## 💻 SQL Analysis

The project is divided into multiple SQL analysis modules.

<details open>
<summary><strong>01. Database Creation</strong></summary>

- Database creation
- Table creation
- Primary and foreign key concepts
- Data types and constraints

</details>

<details>
<summary><strong>02. Basic Business Analysis</strong></summary>

- Total orders
- Total customers
- Total products
- Order status distribution
- Basic business KPIs
- Aggregate calculations

</details>

<details>
<summary><strong>03. Sales & Revenue Analysis</strong></summary>

- Total revenue
- Total profit
- Profit margin
- Average Order Value (AOV)
- Monthly revenue trends
- Category-wise revenue
- Yearly sales performance

</details>

<details>
<summary><strong>04. Advanced SQL Analysis</strong></summary>

- Customer segmentation
- RFM analysis
- Top-performing products
- High-value customer identification
- Product ranking
- Geographic analysis
- Payment-method analysis
- Advanced business insights

</details>

---

## 📊 Key Business Results

The original dataset analysis produced the following results:

| KPI | Business Result |
|---|---:|
| 💰 Total Revenue | ₹78.47 Cr |
| 📈 Total Profit | ₹23.45 Cr |
| 📊 Profit Margin | 29.88% |
| 📦 Delivered Orders | 28,683 |
| 🛍️ Average Order Value | ₹27,357.58 |

---

## 💡 Business Insights

### 🏆 1. Category Performance

**Electronics** generated the highest revenue and profit among all product categories, followed by Home & Kitchen and Sports.

### 🌍 2. Geographic Performance

**Gujarat** generated the highest revenue, followed by Kerala and Telangana.

### 💳 3. Payment Performance

**UPI** generated the highest revenue among the available payment methods.

### 👥 4. Customer Segmentation

RFM analysis identified the following customer segments:

| Customer Segment | Description |
|---|---|
| Champions | Highest-value and most engaged customers |
| Loyal Customers | Customers with consistent purchasing behavior |
| Potential Loyalists | Customers with potential for long-term retention |
| At Risk | Previously active customers with reduced engagement |
| Lost Customers | Customers who have stopped purchasing |
| Others | Remaining customer groups |

### 🎯 5. Customer Demographics

The **36–45 age group** contributed the highest revenue among the analyzed age groups.

---

## 🚀 Business Recommendations

| Business Area | Recommendation |
|---|---|
| Product Strategy | Prioritize high-performing Electronics products |
| Customer Retention | Develop loyalty programs for Champions |
| Customer Engagement | Target At-Risk customers with retention campaigns |
| Payment Strategy | Improve the UPI payment experience |
| Geographic Strategy | Focus on Gujarat, Kerala and Telangana |
| Marketing Strategy | Target the 36–45 age group with relevant offers |

---

## 📁 Project Structure

```text
E-Commerce-Sales-Performance-Analysis/
│
├── data/
│   ├── raw_data/
│   │   ├── customers.csv
│   │   ├── orders.csv
│   │   ├── order_items.csv
│   │   └── products.csv
│   │
│   └── cleaned_data/
│       ├── customers_cleaned.csv
│       ├── orders_cleaned.csv
│       ├── order_items_cleaned.csv
│       └── products_cleaned.csv
│
├── sql/
│   ├── 1_create_table.sql
│   ├── 2_basic_business_analysis.sql
│   ├── 3_sales_analysis.sql
│   └── 4_advanced_analysis.sql
│
└── README.md
```

---

## ⚙️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/mdsajidhussain0786/E-Commerce-Sales-Performance-Analysis.git
```

### Step 2: Open MySQL Workbench

Open MySQL Workbench and connect to your MySQL Server.

### Step 3: Create Database and Tables

Execute the following SQL file:

```sql
source sql/1_create_table.sql;
```

Alternatively, open the SQL file in MySQL Workbench and execute its queries.

### Step 4: Import Dataset

Import the raw or cleaned CSV datasets into their respective database tables according to the table structure.

### Step 5: Execute SQL Analysis

Run the following SQL files in sequence:

1. `2_basic_business_analysis.sql`
2. `3_sales_analysis.sql`
3. `4_advanced_analysis.sql`

### Step 6: Explore Business Insights

Review the SQL query outputs to understand sales performance, customer behavior, product profitability, and business trends.

---

## 📚 SQL Concepts Covered

<details>
<summary><strong>📖 Click to explore SQL skills</strong></summary>

| SQL Category | Concepts |
|---|---|
| Basic SQL | SELECT, WHERE, DISTINCT, ORDER BY, LIMIT |
| Filtering | IN, BETWEEN, LIKE, AND, OR |
| Aggregation | COUNT, SUM, AVG, MIN, MAX |
| Grouping | GROUP BY, HAVING |
| Joins | INNER JOIN, LEFT JOIN, RIGHT JOIN, SELF JOIN |
| Subqueries | Single-row, Multi-row, Correlated |
| CTEs | WITH Clause |
| Window Functions | ROW_NUMBER, RANK, DENSE_RANK |
| Analytical Functions | LAG, LEAD |
| Conditional Logic | CASE, COALESCE |
| Database Management | CREATE, ALTER, UPDATE |
| Optimization | Indexing and Query Optimization |
| Business Analytics | RFM and Customer Segmentation |

</details>

---

## 🏁 Conclusion

The **E-Commerce Sales Performance Analysis** project demonstrates the practical application of MySQL and SQL in solving real-world business problems.

Through data validation, relational joins, subqueries, CTEs, window functions, and analytical queries, the project provides insights into revenue performance, customer behavior, product profitability, and sales trends.

This project showcases practical SQL skills, analytical thinking, database management, and the ability to translate business questions into meaningful data-driven insights.

---

## 👨‍💻 Author

**Md Sajid Hussain**

[![GitHub](https://img.shields.io/badge/GitHub-mdsajidhussain0786-black?logo=github)](https://github.com/mdsajidhussain0786)

**If you find this project useful, consider giving it a ⭐ on GitHub!**
