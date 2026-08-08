# Sales Insights Data Analysis Dashboard

A data analytics and business intelligence project built with **Power
BI, MySQL, SQL, and Power Query** to analyze sales performance for a
computer hardware business.

The project follows an end-to-end analytics workflow: connecting to a
MySQL database, exploring and validating sales data using SQL, cleaning
and transforming data with Power Query, building a data model in Power
BI, and developing an interactive dashboard to generate business
insights.

------------------------------------------------------------------------

## 📌 Project Overview

The objective of this project was to transform raw sales transaction
data into an interactive business intelligence dashboard that helps
analyze revenue, sales quantity, market performance, customer
performance, product performance, and revenue trends.

The project uses **MySQL** as the data source and **Power BI** for data
transformation, modeling, visualization, and reporting.

### Main Workflow

``` text
MySQL Database
      │
      ▼
SQL Data Exploration
      │
      ▼
Data Validation & Quality Checks
      │
      ▼
Power BI / Power Query
      │
      ▼
Data Cleaning & Transformation
      │
      ▼
Data Modeling
      │
      ▼
KPI & Visualization Development
      │
      ▼
Interactive Sales Insights Dashboard
```

------------------------------------------------------------------------

# 🚀 Key Features

## 🗄️ 1. MySQL Database & SQL Analysis

The project uses a MySQL sales database containing transaction,
customer, product, market, and date-related information.

SQL was used to explore the data and understand its structure before
building the dashboard.

### SQL Analysis Included

-   Checking available currencies
-   Identifying invalid or negative sales transactions
-   Counting transactions by currency
-   Exploring product codes for specific markets
-   Joining sales transaction data with date information
-   Calculating revenue using aggregation functions
-   Filtering sales data by year and market
-   Investigating data quality and inconsistencies

Example analysis areas include:

``` text
Transactions
     ↓
Data Quality Checks
     ↓
Filtering & Aggregation
     ↓
JOIN Operations
     ↓
Revenue & Sales Analysis
```

------------------------------------------------------------------------

## 🧹 2. Data Cleaning & Transformation

Power Query was used within Power BI to prepare the data for analysis.

The transformation process included:

-   Handling invalid transaction records
-   Standardizing inconsistent currency values
-   Transforming and preparing fields for analysis
-   Creating analysis-ready datasets
-   Preparing data for relationships and dashboard reporting

------------------------------------------------------------------------

## 🧩 3. Data Modeling

The cleaned datasets were structured in Power BI to support analysis
across different business dimensions.

The model connects sales information with relevant dimensions such as:

-   Products
-   Customers
-   Markets
-   Dates

This allows the dashboard to analyze sales performance from multiple
perspectives.

------------------------------------------------------------------------

## 📊 4. KPI Reporting

The dashboard includes key performance indicators that provide a
high-level overview of sales performance.

### Main KPIs

-   **Revenue:** 984.81M
-   **Sales Quantity:** 2M

These KPI cards provide a quick summary of the overall business
performance represented in the dataset.

------------------------------------------------------------------------

## 🌍 5. Market Performance Analysis

The dashboard provides market-wise analysis of both revenue and sales
quantity.

Users can compare markets such as:

-   Delhi NCR
-   Mumbai
-   Ahmedabad
-   Bhopal
-   Nagpur
-   Kochi
-   Chennai
-   Kanpur
-   Hyderabad
-   Patna
-   Lucknow
-   Surat
-   Bhubaneswar
-   Bengaluru

This helps identify markets contributing significantly to overall sales
performance.

------------------------------------------------------------------------

## 👥 6. Customer Performance Analysis

A **Top 5 Customers** visualization was created to identify customers
generating the highest revenue.

The dashboard highlights customers such as:

-   Electricalsara Stores
-   Electricalslytical
-   Excel Stores
-   Premium Stores
-   Nixon

This enables comparison of customer-level revenue contribution.

------------------------------------------------------------------------

## 📦 7. Product Performance Analysis

A **Top 5 Products** visualization was created to analyze product-level
revenue performance.

The dashboard includes product-level revenue comparisons and also
highlights blank/missing product mappings, which can be investigated as
part of data-quality validation.

------------------------------------------------------------------------

## 📈 8. Revenue Trend Analysis

The dashboard includes a revenue trend visualization covering the
available period from **2018 to 2020**.

This allows users to observe changes in revenue over time and identify
periods of higher or lower sales performance.

------------------------------------------------------------------------

## 🎛️ 9. Interactive Dashboard

The Power BI report includes interactive filtering capabilities for
exploring the data across different time periods.

Users can analyze the dashboard based on:

-   Year
-   Month
-   Market
-   Customer
-   Product

The interactive design allows users to explore different aspects of the
sales data without manually changing the underlying queries.

------------------------------------------------------------------------

# 🛠️ Tech Stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  **Power BI**                        Dashboard development,
                                      visualization, KPI reporting, and
                                      business intelligence

  **MySQL**                           Relational database used as the
                                      primary data source

  **SQL**                             Data exploration, filtering, joins,
                                      aggregation, and revenue analysis

  **Power Query**                     Data cleaning and transformation

  **Data Modeling**                   Establishing relationships between
                                      datasets
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 🔄 How It Works

### Step 1 --- Connect to the Database

Sales data is stored in a MySQL database and accessed for analysis.

``` text
MySQL Database
      ↓
Sales Data
```

### Step 2 --- Explore the Data Using SQL

SQL queries are used to understand the dataset, identify data quality
issues, and perform initial analysis.

``` text
Raw Data
   ↓
SQL Queries
   ↓
Data Exploration
   ↓
Data Quality Checks
```

### Step 3 --- Load Data into Power BI

The relevant data is connected to Power BI for further preparation and
analysis.

### Step 4 --- Clean and Transform the Data

Power Query is used to clean and transform the data before
visualization.

``` text
Raw Data
   ↓
Power Query
   ↓
Cleaning & Transformation
   ↓
Analysis-Ready Data
```

### Step 5 --- Build the Data Model

Relationships are established between relevant tables to support
cross-dimensional analysis.

### Step 6 --- Create KPIs and Visualizations

Power BI visuals are developed to track:

-   Revenue
-   Sales Quantity
-   Market Performance
-   Customer Performance
-   Product Performance
-   Revenue Trends

### Step 7 --- Analyze Business Performance

The completed dashboard provides an interactive view of sales
performance and enables users to explore business trends and
comparisons.

------------------------------------------------------------------------

# 📊 Dashboard Highlights

The final dashboard contains:

-   Revenue KPI
-   Sales Quantity KPI
-   Revenue by Markets
-   Sales Quantity by Markets
-   Top 5 Customers
-   Top 5 Products
-   Revenue Trend
-   Interactive time-based filters

### Dashboard Metrics

  Metric               Value
  ---------------- ---------
  Revenue            984.81M
  Sales Quantity          2M

------------------------------------------------------------------------

# 📸 Project Screenshots

## Power BI Sales Insights Dashboard

![Sales Insights Dashboard](screenshots/sales-insights-dashboard.jpg)

![Data Modeling](screenshots/data-modeling.png)
------------------------------------------------------------------------

# 💡 Key Analytical Concepts

This project demonstrates practical implementation of:

-   **SQL Data Analysis**
-   **Exploratory Data Analysis (EDA)**
-   **Data Quality Assessment**
-   **Data Cleaning**
-   **Data Transformation**
-   **Power Query**
-   **Data Modeling**
-   **KPI Reporting**
-   **Data Visualization**
-   **Dashboard Development**
-   **Business Intelligence**
-   **Revenue Analysis**
-   **Sales Performance Analysis**
-   **Business Insight Generation**

------------------------------------------------------------------------

# 📈 Project Outcomes

The project demonstrates how raw transactional data can be transformed
into an interactive business intelligence solution.

Key outcomes include:

-   Centralized sales performance reporting
-   Revenue and sales quantity monitoring
-   Market-level performance comparison
-   Identification of top customers
-   Product-level revenue analysis
-   Revenue trend analysis
-   Interactive business reporting through Power BI
-   Practical application of SQL and data transformation techniques

------------------------------------------------------------------------

# 🔮 Future Improvements

Potential improvements for future versions include:

### 🧹 Enhanced Data Quality Handling

Investigate and resolve blank product mappings and other data-quality
issues identified during dashboard validation.

### 📊 Additional KPIs

Add metrics such as:

-   Profit
-   Profit Margin
-   Average Order Value
-   Customer Growth

where the required data is available.

### 📅 Advanced Time Analysis

Add:

-   Month-over-month growth
-   Year-over-year growth
-   Moving averages
-   Seasonal analysis

### 🎯 Target vs Actual Analysis

Introduce sales targets and compare actual performance against targets
if target data becomes available.

### 🔎 Advanced Filtering

Add more granular filtering by:

-   Product category
-   Customer segment
-   Market
-   Product
-   Time period

------------------------------------------------------------------------

# 👨‍💻 Author

**Taha Ahemad**

Computer Engineering Graduate | AI Automation | AI Engineering | Data Analytics

- **LinkedIn:** [Taha Ahemad](https://www.linkedin.com/in/tahaahemad/)
- **GitHub:** [tahaahemadprojects](https://github.com/tahaahemadprojects)

------------------------------------------------------------------------

⭐ If you found this project useful, feel free to explore the repository
and connect with me on LinkedIn.
