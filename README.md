# Retail Sales & Customer Analytics Dashboard

## Project Overview

This project presents an end-to-end Data Science and Business Intelligence solution using the Brazilian Olist E-commerce dataset. The objective was to transform raw transactional data into actionable business insights through data cleaning, exploratory data analysis (EDA), and an interactive Power BI dashboard.

The project demonstrates practical skills in Python, data wrangling, business analytics, data visualization, and dashboard development.

---

## Business Problem

E-commerce businesses generate large amounts of transactional data, but without proper analysis it is difficult to answer important business questions such as:

- How is revenue changing over time?
- Which product categories generate the most revenue?
- Which geographical regions perform best?
- How does delivery performance affect customer satisfaction?
- What percentage of orders are successfully delivered?

This project aims to answer these questions using data-driven analysis.

---

## Dataset

**Dataset:** Olist Brazilian E-commerce Public Dataset

**Source:**
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The project integrates multiple related datasets including:

- Customers
- Orders
- Order Items
- Payments
- Reviews
- Products
- Sellers
- Product Category Translation

---

## Technologies Used

### Programming

- Python

### Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn

### Business Intelligence

- Microsoft Power BI

### Development Environment

- Jupyter Notebook
- Power BI Desktop
- Git
- GitHub

---

# Project Workflow

## 1. Data Loading

Imported multiple CSV datasets into Python.

---

## 2. Data Cleaning

Performed:

- Missing value analysis
- Duplicate removal
- Data type conversion
- Date formatting
- Feature engineering

Created new variables including:

- Purchase Month
- Purchase Year
- Purchase Hour
- Delivery Days
- Revenue
- Total Customer Cost

---

## 3. Data Integration

Merged multiple relational datasets using common keys such as:

- customer_id
- order_id
- product_id
- seller_id

to produce one analytical dataset.

---

## 4. Exploratory Data Analysis (EDA)

Performed business-focused analysis including:

- Monthly Revenue Trend
- Orders by Hour
- Orders by Weekday
- Revenue by Product Category
- Revenue by State
- Average Product Prices
- Delivery Time Analysis
- Customer Rating Analysis

Each analysis included business insights and recommendations.

---

## 5. Power BI Dashboard

Developed an interactive executive dashboard containing:

### KPI Cards

- Total Revenue
- Total Orders
- Total Customers
- Average Customer Rating
- Average Delivery Days

### Interactive Visualizations

- Monthly Revenue Trend
- Top 10 Product Categories by Revenue
- Revenue by State
- Order Status Distribution
- Customer Rating by Delivery Time

### Interactive Filters

- Purchase Year
- Customer State
- Product Category

---

# Dashboard Preview

> Retail Sales & Customer Analytics Dashboard.png


---

# Key Business Insights

## Revenue Performance

Revenue increased steadily throughout 2017 before stabilising during 2018, indicating sustained business growth.

---

## Product Performance

Health & Beauty, Watches & Gifts, and Bed Bath Table generated the highest revenue, suggesting strong customer demand within these categories.

---

## Geographic Performance

Revenue is concentrated in a few key Brazilian states, with São Paulo contributing the largest share of sales.

---

## Customer Satisfaction

Customer ratings decline as delivery times increase, demonstrating the importance of efficient logistics.

---

## Operational Performance

More than 97% of customer orders were successfully delivered, indicating a highly effective fulfilment process.

---

# Business Recommendations

- Continue investing in high-performing product categories.
- Improve marketing strategies in lower-performing regions.
- Reduce delivery times to improve customer satisfaction.
- Investigate causes of cancelled and unavailable orders.
- Exclude incomplete reporting periods when presenting business performance.

---

# Project Structure

```
Retail-Sales-Customer-Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│
├── dashboard/
│   ├── Retail_Sales_Customer_Analytics.pbix
│
├── images/
│   ├── dashboard.png
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

# How to Run the Project

## Python Analysis

```bash
pip install -r requirements.txt
```

Run the notebooks in order:

```
01_data_loading.ipynb

02_data_cleaning.ipynb

03_exploratory_data_analysis.ipynb
```

---

## Power BI Dashboard

Open:

```
Retail_Sales_Customer_Analytics.pbix
```

using Microsoft Power BI Desktop.

---

# Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Feature Engineering
- Exploratory Data Analysis
- Business Intelligence
- Data Visualization
- Dashboard Development
- Data Storytelling
- Business Recommendations
- Power BI
- Python
- Pandas

---

# Author

**Chiedoziem Onyekachi Ugwuja**

MSc Artificial Intelligence & Data Science

GitHub: https://github.com/uedoziem

LinkedIn: https://www.linkedin.com/in/chiedoziem-ugwuja-msc-676a61359/

---
