# 📊 Transaction Dataset Analysis

## 📌 Project Overview

This project performs exploratory data analysis (EDA) on a retail transaction dataset to uncover business insights related to:

* Sales performance
* Customer behavior
* Product and service performance
* Geographic trends
* Seasonal patterns
* Payment method analysis

The goal is to help businesses make data-driven decisions regarding marketing, inventory planning, and revenue optimization.

---

## 📂 Dataset Description

The dataset contains transactional records including:

* **t_date** – Date of purchase
* **cust_id** – Unique identifier for each customer
* **services** – Type of service offered
* **products_used** – Broad product classification
* **t_amt** – Transaction amount (revenue)
* **state** – Customer’s state
* **city** – Customer’s city
* **t_details** – Mode of payment (Credit/Debit/etc.)

Each row represents one transaction.

---

## 🎯 Objectives

The analysis answers key business questions such as:

### 🔹 Sales Analysis

* Total sales revenue
* Highest revenue month
* Quarterly performance
* Monthly sales trend
* Highest single transaction

### 🔹 Customer Analysis

* Number of unique customers
* Average transaction per customer
* Repeat buyer percentage
* Top-spending customers
* Multi-category purchasing behavior

### 🔹 Product & Service Insights

* Top revenue-generating products
* Most popular services
* Highest contributing product categories
* Average transaction amount per service
* Underperforming service categories

### 🔹 Geographic Analysis

* Highest revenue-generating state
* City with most transactions
* State-wise average spending
* Regional product preferences

### 🔹 Payment Analysis

* Number of credit transactions
* Revenue from credit payments
* Spending comparison between payment methods

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **Matplotlib** – Visualization

---

## 📈 Key Insights Generated

The analysis helps identify:

* High-performing product categories
* States and cities with maximum revenue
* Seasonal demand patterns
* Customer retention trends
* Popular payment methods
* Opportunities for inventory and marketing optimization

---

## 🚀 How to Run

1. Install required libraries:

```bash
pip install pandas matplotlib
```

2. Load dataset:

```python
import pandas as pd

transactions = pd.read_csv("transactions.csv")
```

3. Run analysis scripts to generate insights.

---

## 💡 Business Impact

This analysis supports:

* Better inventory planning
* Targeted marketing strategies
* Revenue growth optimization
* Identification of loyal customers
* Service performance evaluation

---

## 📌 Conclusion

The project demonstrates how transactional data can be transformed into actionable business insights using Python and data analysis techniques. It provides a structured approach to understanding customer behavior, product demand, and revenue patterns.