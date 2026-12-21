# E-commerce SQL BI Analysis

![Dashboard Overview](images/dashboard-overview.png)

## Overview

This project demonstrates an end-to-end Business Intelligence workflow using **PostgreSQL, SQL and Power BI** to analyse 743,486 transaction records from a synthetic e-commerce dataset.

The project involved importing and structuring transactional data in PostgreSQL, developing a reusable analytical reporting view, and writing SQL queries to investigate financial performance, customer purchasing behaviour, product performance, marketing effectiveness and data quality.

The resulting PostgreSQL reporting layer was connected to Power BI to support interactive business reporting.

The project demonstrates practical SQL and BI skills, including data preparation, database views, aggregations, Common Table Expressions (CTEs), window functions, financial reconciliation and analytical reporting.

---

## Business Problem

Retail businesses generate large volumes of transactional data, but raw operational datasets are rarely structured for effective reporting.

The objective was to develop a reusable SQL reporting layer capable of answering key business questions:

- How much revenue and profit does the business generate?
- Which customers and products contribute the most revenue?
- How does financial performance change over time?
- Which countries and marketing channels generate the most revenue?
- How do discounted and non-discounted transactions compare?
- What is the financial impact of credit notes and bad-debt adjustments?
- Are the underlying customer and churn fields reliable enough for reporting?

The project combines financial analysis with source-data validation to demonstrate how SQL can support reliable business reporting.

---

## Dataset

**Synthetic E-commerce Sales Dataset**

The dataset contains:

| Dataset characteristic | Volume |
|---|---:|
| Transaction records | **743,486** |
| Sales invoices | **32,755** |
| Credit-note invoices | **6,220** |
| Identified customers | **5,027** |
| Analysis period | **2009–2011** |

Additional fields include:

- Product descriptions, categories and subcategories.
- Customer demographics and segments.
- Marketing channels.
- Country information.
- Revenue, profit and discount attributes.
- Churn indicators.

The dataset is synthetic and does not represent the actual trading records of a specific retailer.

Transactions with missing Customer IDs were retained to preserve financial reporting completeness. Identified customer analysis excludes anonymous transactions where appropriate.

---

## Data Preparation

The reporting layer was developed in PostgreSQL using a reusable analytical view.

### PostgreSQL Reporting View

![SQL Reporting View](images/sql-reporting-overview.png)

The preparation process included:

- Importing the source CSV into PostgreSQL.
- Creating the `sales_data` table.
- Developing the reusable `v_clean_ecommerce_data` view.
- Standardising data types through explicit casting.
- Excluding records without invoice identifiers.
- Retaining transactions with NULL customer IDs.
- Establishing a consistent reporting layer for downstream SQL analysis and Power BI.

The analytical view provides a consistent foundation for the project's reporting queries without repeatedly applying the same preparation logic.

---

## SQL Analysis

The project contains **12 SQL scripts** covering financial performance, customer and product analysis, operational trends and data quality.

### 1. Sales & Financial Performance

- Gross sales revenue and profit.
- Sales invoice counts.
- Invoice-level Average Order Value.
- Net revenue and profit after credit notes and bad-debt adjustments.
- Financial reconciliation.

### 2. Monthly Performance

- Monthly revenue and profit.
- Monthly sales invoice volumes.
- Month-on-month revenue growth.
- Previous-month comparisons using `LAG()`.

![Month-on-Month Growth Analysis](images/sql-month-over-month-metrics.png)

### 3. Customer Analysis

- Top customers by gross sales revenue.
- Customer-level revenue rankings.
- Ranking techniques using `RANK()` and other window functions.

Customer-level analysis focuses on identified customers and avoids making unsupported demographic or segmentation claims.

### 4. Product Analysis

- Revenue and profit by category and subcategory.
- Top products by revenue.
- Top products by profit.
- Product revenue rankings.

Product descriptions may include service, postage and other non-physical entries alongside physical products.

### 5. Country Analysis

- Revenue and profit by country.
- Identified customer counts.
- Geographic sales distribution.

### 6. Marketing Analysis

- Revenue and profit by marketing channel.
- Identified customer counts.
- Marketing channel performance rankings.
- Investigation of transactions without an assigned marketing channel.

### 7. Discount Analysis

- Discounted versus non-discounted transaction comparisons.
- Average revenue and profit per transaction row.
- Total revenue and profit by discount status.

These comparisons are observational and do not establish that discounts caused differences in profitability.

### 8. Churn & Data Quality Analysis

- Distribution of churn flags across transactions.
- Customer-level consistency checks.
- Investigation of conflicting churn indicators.
- Assessment of customer demographic and segment reliability.

The churn field was investigated for data quality rather than used to publish an unreliable customer churn rate.

### 9. Credit-Note Analysis

- Credit-note invoice counts.
- Credit-note transaction volumes.
- Revenue and profit impact.
- Credit-note activity by product category.

Credit notes were analysed separately from sales invoices. They represent financial adjustments and should not automatically be interpreted as individual physical product returns.

### SQL Techniques Demonstrated

The project uses a range of SQL techniques commonly applied in Business Intelligence and analytical reporting:

- Common Table Expressions (CTEs).
- Aggregate functions.
- Conditional logic.
- Joins and subqueries.
- Window functions.
- `LAG()`.
- `ROW_NUMBER()`.
- `RANK()`.
- `DENSE_RANK()`.
- Running totals.
- Month-on-month growth calculations.

---

## Results & Key Findings

### Financial Performance

The SQL reporting layer produced the following reconciled financial results:

| KPI | Result |
|---|---:|
| Gross Sales Revenue | **£14,531,923.10** |
| Gross Sales Profit | **£5,837,332.13** |
| Net Revenue | **£13,405,009.26** |
| Net Profit | **£5,391,514.65** |
| Sales Invoices | **32,755** |
| Average Order Value | **£443.66** |
| Credit-Note Invoices | **6,220** |
| Credit-Note Revenue Impact | **-£990,361.82** |
| Bad-Debt Revenue Impact | **-£136,552.02** |
| Identified Customers | **5,027** |

Net revenue and net profit account for credit-note activity and bad-debt adjustments.

Average Order Value is calculated using invoice-level sales revenue divided by the number of sales invoices, rather than averaging individual transaction rows.

### Commercial Findings

- Gross sales revenue exceeded **£14.5 million**, with net revenue of approximately **£13.4 million** after credit notes and bad-debt adjustments.
- Net profit was approximately **£5.39 million**.
- The average sales invoice value was **£443.66**.
- The UK accounted for approximately **85.5% of gross sales revenue**.
- Referral was the highest-performing named marketing channel by gross revenue and profit, although the four named channels produced relatively similar results.
- Transactions without an assigned marketing channel represented approximately **£2.22 million in gross sales revenue**.
- December 2010 was the highest-revenue full month in the reporting period.
- Kitchen had the largest credit-note value among the six product categories.

### Data Quality Findings

The analysis identified several limitations in the source data that affected the reliability of certain customer-level metrics.

**Missing Customer IDs**

- 169,916 transaction rows (approximately 22.8%) had no Customer ID.
- These transactions were retained for financial reporting but excluded from identified customer-level analysis.

**Inconsistent Customer Attributes**

Multiple values were recorded for the same customer across different transactions:

| Attribute | Customers with multiple recorded values |
|---|---:|
| Customer Segment | 4,854 |
| Gender | 4,824 |
| Age | 4,885 |

These inconsistencies meant the fields could not be reliably used for customer segmentation or demographic conclusions.

**Inconsistent Churn Indicators**

- 4,816 of 5,027 identified customers (approximately 95.8%) had conflicting churn flags across their transactions.
- Consequently, a reliable customer churn rate could not be established.

**Credit Notes & Bad Debt**

- Credit notes generated a negative revenue impact of **£990,361.82**.
- Three bad-debt adjustment records generated a further negative revenue impact of **£136,552.02**.
- These adjustments were separated from gross sales reporting to avoid inflating sales invoice counts or misrepresenting sales performance.

These findings demonstrate the importance of assessing source-data reliability and defining financial metrics consistently before developing business reports.

---

## Power BI Dashboard

The PostgreSQL reporting view was connected directly to Power BI to create an interactive dashboard for exploring business performance.

The dashboard covers:

- Executive financial KPIs.
- Monthly revenue and profit trends.
- Customer purchasing analysis.
- Product and category performance.
- Geographic sales distribution.
- Marketing channel performance.
- Credit-note activity.
- Interactive filtering.

Customer demographic, segment and churn fields were investigated separately and excluded from validated customer-level conclusions because of inconsistencies in the source data.

![Power BI Dashboard](images/dashboard-product.png)

---

## Technologies & Tools

| Category | Technologies |
|---|---|
| Query Language | SQL |
| Database | PostgreSQL |
| Business Intelligence | Power BI Desktop |
| Database Management | pgAdmin 4 |
| Development | Visual Studio Code |
| Version Control | Git and GitHub |

---

## Repository Structure

```text
ecommerce-sql-bi-analysis/
│
├── data/
│   └── .gitkeep.txt
│
├── images/
│   ├── dashboard-overview.png
│   ├── dashboard-customers.png
│   ├── dashboard-products.png
│   ├── dashboard-marketing-returns.png
│   ├── sql-reporting-overview.png
│   ├── sql-month-over-month-metrics.png
│   ├── sql-customer-rank.png
│   ├── sql-returns-analysis.png
│   └── sql-running-total.png
│
├── powerbi/
│   └── project-02-sql-bi-analysis.pbix
│
├── sql/
│   ├── 01_init_sales_schema.sql
│   ├── 02_transform_sales_view.sql
│   ├── 03_analytics_mom_metrics.sql
│   ├── 04_sales_overview.sql
│   ├── 05_customer_analysis.sql
│   ├── 06_product_analysis.sql
│   ├── 07_country_analysis.sql
│   ├── 08_marketing_analysis.sql
│   ├── 09_discount_analysis.sql
│   ├── 10_churn_analysis.sql
│   ├── 11_intermediate_analysis.sql
│   └── 12_returns_analysis.sql
│
├── .gitignore
├── LICENSE
└── README.md
```

Source datasets are excluded from version control.

---

## Related Project

**Python Monthly Reporting Pipeline**

A complementary project using Python to automate data ingestion, cleaning, KPI generation and monthly reporting through a reusable ETL pipeline.

Repository:

https://github.com/pahenda-analytics/python-monthly-reporting-pipeline

---

## Author

**Data Analytics & Business Intelligence Portfolio**

GitHub: https://github.com/pahenda-analytics
