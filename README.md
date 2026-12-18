# 🛒 E-Commerce Sales Performance Analysis

\<p align="center">
&#x20; \<strong>SQL | MySQL | Business Analytics\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Database-MySQL-blue?logo=mysql&logoColor=white](https://img.shields.io/badge/Database-MySQL-blue?logo=mysql\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Language-SQL-orange?logo=mysql&logoColor=white](https://img.shields.io/badge/Language-SQL-orange?logo=mysql\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Tool-MySQL%20Workbench-blue](https://img.shields.io/badge/Tool-MySQL%20Workbench-blue)" />
&#x20; \<img src="[https://img.shields.io/badge/Project-Data%20Analytics-success](https://img.shields.io/badge/Project-Data%20Analytics-success)" />
\</p>

---

## 📌 Project Overview

**E-Commerce Sales Performance Analysis** is a SQL-based data analytics project designed to explore e-commerce sales, customer purchasing behavior, product performance, revenue trends, and profitability.

Using **MySQL**, this project transforms raw transactional data into meaningful business insights through data validation, SQL queries, advanced analysis, and business reporting.

🎯 **Main Goal:** Understand business performance and support data-driven decision-making using SQL.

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

| No. | Business Question                                      |
| --- | ------------------------------------------------------ |
| 01  | What is the overall revenue and profit?                |
| 02  | Which product categories generate the highest revenue? |
| 03  | Which products perform best and worst?                 |
| 04  | How does revenue change month by month?                |
| 05  | Which states generate the highest sales?               |
| 06  | Who are the highest-value customers?                   |
| 07  | Which payment method generates the most revenue?       |
| 08  | How frequently do customers purchase?                  |
| 09  | Which customers are at risk of being lost?             |
| 10  | What are the major business opportunities?             |

---

## 📂 Dataset

The project uses a synthetic e-commerce dataset representing an Indian online retail business.

### Database Tables

| Table Name    | Description                                                          |
| ------------- | -------------------------------------------------------------------- |
| `customers`   | Customer details, age, gender, city and state                        |
| `products`    | Product names, categories, brands, cost and selling prices           |
| `orders`      | Order dates, customer details, payment methods, discounts and status |
| `order_items` | Purchased products, quantities and unit prices                       |

### Dataset Statistics

| Dataset     | Total Records |
| ----------- | ------------: |
| Customers   |        10,000 |
| Products    |         1,000 |
| Orders      |        50,000 |
| Order Items |       102,559 |
| **Total**   |   **163,559** |

---

## 🧹 Data Cleaning & Validation

Data quality checks were performed using SQL to identify inconsistencies and improve data reliability.

\<details>
\<summary>\<strong>🔍 Click to view data quality checks\</strong>\</summary>

- Duplicate customer identification
- NULL value detection
- Missing value analysis
- Invalid quantity identification
- Customer and order relationship validation
- Product and order-item relationship validation
- Data consistency checks
- Record count verification

\</details>

---

## 🛠️ Tools & Technologies

| Technology      | Purpose                           |
| --------------- | --------------------------------- |
| MySQL           | Database management               |
| SQL             | Data cleaning and analysis        |
| MySQL Workbench | SQL query execution               |
| Git             | Version control                   |
| GitHub          | Project documentation and hosting |

---

## 💻 SQL Analysis

The project is divided into multiple SQL analysis modules.

\<details open>
\<summary>\<strong>01. Database Creation\</strong>\</summary>

- Database creation
- Table creation
- Primary and foreign key concepts
- Data types and constraints

\</details>

\<details>
\<summary>\<strong>02. Basic Business Analysis\</strong>\</summary>

- Total orders
- Total customers
- Total products
- Order status distribution
- Basic business KPIs
- Aggregate calculations

\</details>

\<details>
\<summary>\<strong>03. Sales & Revenue Analysis\</strong>\</summary>

- Total revenue
- Total profit
- Profit margin
- Average Order Value
- Monthly revenue trends
- Category-wise revenue
- Yearly sales performance

\</details>

\<details>
\<summary>\<strong>04. Advanced SQL Analysis\</strong>\</summary>

- Customer segmentation
- RFM analysis
- Top-performing products
- High-value customer identification
- Product ranking
- Geographic analysis
- Payment-method analysis
- Advanced business insights

\</details>

---

## 📊 Key Business Results

The original dataset analysis produced the following results:

| KPI                     | Business Result |
| ----------------------- | --------------: |
| 💰 Total Revenue        |       ₹78.47 Cr |
| 📈 Total Profit         |       ₹23.45 Cr |
| 📊 Profit Margin        |          29.88% |
| 📦 Delivered Orders     |          28,683 |
| 🛍️ Average Order Value |      ₹27,357.58 |

---

## 💡 Business Insights

### 🏆 Category Performance

**Electronics** generated the highest revenue and profit, followed by Home & Kitchen and Sports.

### 🌍 Geographic Performance

**Gujarat** generated the highest revenue, followed by Kerala and Telangana.

### 💳 Payment Performance

**UPI** generated the highest revenue among the available payment methods.

### 👥 Customer Segmentation

RFM analysis identified the following customer segments:

- Champions
- Loyal Customers
- Potential Loyalists
- At Risk
- Lost Customers
- Others

### 🎯 Customer Demographics

The **36–45 age group** contributed the highest revenue among the analyzed age groups.

---

## 🚀 Business Recommendations

| Business Area       | Recommendation                                    |
| ------------------- | ------------------------------------------------- |
| Product Strategy    | Prioritize high-performing Electronics products   |
| Customer Retention  | Develop loyalty programs for Champions            |
| Customer Engagement | Target At-Risk customers with retention campaigns |
| Payment Strategy    | Improve the UPI payment experience                |
| Geographic Strategy | Focus on Gujarat, Kerala and Telangana            |
| Marketing Strategy  | Target the 36–45 age group with relevant offers   |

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

**Step 1:** Clone the repository.

```bash
git clone https://github.com/mdsajidhussain0786/E-Commerce-Sales-Performance-Analysis.git
```

**Step 2:** Open MySQL Workbench.

**Step 3:** Create the database and execute:

```text
sql/1_create_table.sql
```

**Step 4:** Import the raw or cleaned CSV datasets into their respective tables, following the table structure.

**Step 5:** Execute the SQL analysis scripts in sequence:

1. `2_basic_business_analysis.sql`
2. `3_sales_analysis.sql`
3. `4_advanced_analysis.sql`

**Step 6:** Explore the SQL outputs and business insights.

---

## 📚 SQL Concepts Covered

\<details> \<summary>\<strong>📖 Click to explore SQL skills\</strong>\</summary>

| SQL Category         | Concepts                                 |
| -------------------- | ---------------------------------------- |
| Basic SQL            | SELECT, WHERE, DISTINCT, ORDER BY, LIMIT |
| Filtering            | IN, BETWEEN, LIKE, AND, OR               |
| Aggregation          | COUNT, SUM, AVG, MIN, MAX                |
| Grouping             | GROUP BY, HAVING                         |
| Joins                | INNER, LEFT, RIGHT, SELF JOIN            |
| Subqueries           | Single-row, Multi-row, Correlated        |
| CTEs                 | WITH Clause                              |
| Window Functions     | ROW_NUMBER, RANK, DENSE_RANK             |
| Analytical Functions | LAG, LEAD                                |
| Conditional Logic    | CASE, COALESCE                           |
| Database Management  | CREATE, ALTER, UPDATE                    |
| Optimization         | Indexing and Query Optimization          |
| Business Analytics   | RFM and Customer Segmentation            |

\</details>

---

## 🏁 Conclusion

The **E-Commerce Sales Performance Analysis** project demonstrates the practical application of MySQL and SQL in solving real-world business problems.

Through data validation, relational joins, subqueries, CTEs, window functions, and analytical queries, the project provides insights into revenue performance, customer behavior, product profitability, and sales trends.

It showcases practical SQL skills, analytical thinking, and the ability to translate business questions into meaningful data-driven insights.

---

## 👨‍💻 Author

**Md Sajid Hussain**

GitHub: [@mdsajidhussain0786](https://github.com/mdsajidhussain0786)

**If you find this project useful, consider giving it a ⭐ on GitHub!**
