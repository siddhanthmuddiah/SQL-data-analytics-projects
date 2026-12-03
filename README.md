# 📊 SQL Data Analytics: Exploratory, Advanced Analysis & Reporting
## 📌 Project Overview

This repository showcases an end-to-end SQL data analytics project built in **T-SQL (SQL Server)** to extract actionable business insights from relational sales data. Structured across 13 modular scripts, the workflow progresses from foundational **Exploratory Data Analysis (EDA)**—examining schemas, dimensions, and core metrics—to **Advanced Analytics**, including time-series trends, cumulative running totals, year-over-year performance comparisons, part-to-whole analysis, and customer/product segmentation. The project concludes with reusable SQL reporting views designed for business intelligence consumption.

---

## 🗺️ Architecture
<img width="1584" height="672" alt="2da" src="https://github.com/user-attachments/assets/f9e7af16-283f-432c-9b17-542e4adc94c1" />

The project has two parts, and the scripts follow them:

- **Exploratory data analysis**, scripts `01` to `06`: you get to know the data, from the tables and dates to the big numbers and the top performers.
- **Advanced analytics**, scripts `07` to `13`: you go deeper with trends, running totals, performance, part-to-whole and segments. Two reports close the project, one for customers and one for products.

---
### 🛠️ Tech Stack & Key Concepts
* **Database & Language:** SQL Server, T-SQL (CTEs, Window Functions, Subqueries, Aggregations, Views)
* **Dataset:** Star-schema sales dataset stored in CSV format inside the `Dataset/` directory
* **Repository Structure:**
  * `Dataset/` – Source CSV files used to populate the analytical tables
  * `b_scripts/` – 13 sequential T-SQL scripts (`01`–`06` for EDA, `07`–`13` for Advanced Analytics & Reporting)
    
---
## ⚙️ Project Requirements & Setup

To reproduce this analysis locally, ensure you have the following tools and files ready:

### 1. Software Prerequisites
* **Database Engine:** [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Developer, Express, or Standard Edition)
* **SQL Client / IDE:** [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) or [Azure Data Studio](https://learn.microsoft.com/en-us/azure-data-studio/download-azure-data-studio)
* **Version Control (Optional):** Git (to clone the repository)

### 2. Data & Schema Setup
* **Source Files:** All required CSV datasets are located in the [`Dataset/`](./Dataset) folder.
* **Database Configuration:** Create a target database (e.g., `DataWarehouseAnalytics`) and import the CSV files into their corresponding fact and dimension tables (`fact_sales`, `dim_customers`, `dim_products`) before executing the scripts in [`b_scripts/`](./b_scripts).

### 3. Execution Order
* Run scripts `01` through `06` first for **Exploratory Data Analysis (EDA)** to validate table structures, date ranges, and baseline metrics.
* Run scripts `07` through `13` sequentially for **Advanced Analytics** and to generate the final reporting views.

---
## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

---
## 🌟 About Me

Hi there! I'm **Siddhanth Muddiah**, a Data Science graduate specializing in data engineering, SQL data warehousing, and  analytics. Feel free to explore my work or connect with me if you'd like to collaborate!
