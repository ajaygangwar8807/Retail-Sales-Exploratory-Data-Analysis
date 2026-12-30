
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-4C72B0)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

# EXPLORATORY DATA ANALYSIS ON RETAIL SALES DATA

A Python-based Exploratory Data Analysis (EDA) project focused on analyzing retail sales transactions to understand sales trends, customer demographics, product performance, and business patterns through statistical analysis and data visualization.

---

## Project Overview

This project explores a retail sales dataset containing **18,045 records and 36 columns**, covering transaction, customer, product, and sales-related information.

The primary objective is to examine the dataset, understand its characteristics, identify meaningful patterns, and extract useful business insights through exploratory data analysis.

The analysis was performed using Python libraries for data manipulation, statistical analysis, and visualization.

---

## Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Retail Sales Transactions |
| Total Records | 18,045 |
| Total Columns | 36 |
| Data Period | 2022–2025 |
| Data Type | Structured CSV Dataset |

The dataset includes information related to:

- Customer demographics
- Transaction details
- Product categories and subcategories
- Sales, costs, and profits
- Order dates and times
- Payment methods
- Shipping and order status
- Customer ratings and inventory levels

---

## Analysis Performed

### 1. Data Loading and Initial Inspection
- Imported the dataset using Pandas.
- Examined dataset dimensions and structure.
- Inspected column names and data types.
- Identified missing values and their percentages.

### 2. Descriptive Statistical Analysis
Calculated and examined:
- Mean
- Median
- Mode
- Standard Deviation

Used descriptive statistics to understand the distribution and variability of numerical variables.

### 3. Time Series Analysis

**Monthly Sales Trend**
- Analyzed monthly revenue variations.
- Identified fluctuations in sales over time.

**Quarterly Sales Trend**
- Compared revenue across different quarters.
- Examined periods of stronger and weaker sales performance.

### 4. Customer Demographics Analysis

**Customer Age Group Distribution**
- Categorized customers into different age groups.
- Examined transaction distribution across age categories.

**Customer Gender Distribution**
- Analyzed gender-based transaction distribution.
- Standardized inconsistent gender labels to improve data consistency.

### 5. Product Analysis

**Top 10 Best-Selling Products**
- Identified the top 10 products based on total quantity sold.
- Compared product demand.

**Revenue by Product Category**
- Calculated total revenue for each product category.
- Compared category-wise revenue contributions.

### 6. Correlation Analysis
- Calculated the correlation matrix for numerical variables.
- Created a correlation heatmap.
- Examined relationships between numerical features.

### 7. Additional Business Insights

**Order Status Distribution**
- Examined the distribution of different order statuses.
- Compared transaction counts across order outcomes.

---

## Visualizations

The project includes visual representations of the analysis, including:

- Monthly Sales Trend
- Quarterly Sales Trend
- Customer Age Group Distribution
- Customer Gender Distribution
- Top 10 Best-Selling Products
- Revenue by Product Category
- Correlation Heatmap
- Order Status Distribution

---

## Business Recommendations

Based on the analysis, the following recommendations were identified:

1. Monitor best-selling products and maintain sufficient inventory to avoid stock shortages.
2. Focus on product categories that generate higher revenue.
3. Use customer demographic insights to develop more relevant marketing strategies.
4. Regularly monitor monthly and quarterly sales trends to understand demand fluctuations and plan inventory and promotional activities.

---

## Key Learnings

Through this project, I gained practical experience in:

- Performing Exploratory Data Analysis (EDA).
- Working with structured datasets using Pandas.
- Applying descriptive statistical techniques.
- Handling missing-value assessment.
- Converting and analyzing date-based data.
- Creating meaningful data visualizations.
- Performing correlation analysis.
- Extracting business insights from raw data.
- Translating analytical findings into business recommendations.

---

## Tools & Technologies

- **Python** – Core programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Jupyter Notebook** – Interactive analysis environment.

---

## Project Structure

```text
Retail-Sales-EDA/
│
├── Dataset/
│   └── sales_transactions_2022_2025.csv
│
├── Visualizations/
│   ├── correlation_heatmap.png 
│   ├── customer_age_distribution.png 
│   ├── customer_gender_distribution.png 
│   ├── monthly_sales_trend.png
│   ├── order_status_distribution.png 
│   ├── quarterly_sales_trend.png
│   ├── revenue_by_product_category.png
│   └── top_10_best_selling_products.png
│
├── Notebook(1).ipynb
│
└── README.md
```

---

## Project Status

**Completed**

This project demonstrates the practical application of Python-based Exploratory Data Analysis, statistical techniques, and data visualization to investigate retail sales data and derive meaningful business insights.

---
