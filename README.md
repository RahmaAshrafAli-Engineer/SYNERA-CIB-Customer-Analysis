# 🏦 SYNERA | CIB Customer & Financial Data Analysis

### Bank 1 – Commercial International Bank (CIB)

**From Customer Data to Financial Intelligence**

<p align="center">
  <img src="https://img.shields.io/badge/Project-SYNERA-2563EB?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Bank-01%20%7C%20CIB-0D9488?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Records-40K-7C3AED?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Python-Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
</p>

## 📌 Project Overview

This repository contains the Customer Data Analysis component of **SYNERA**, a Federated Learning-based financial intelligence graduation project designed to enable collaborative intelligence across multiple banks while preserving data privacy.

The analysis focuses on **Bank 1 (CIB)** and explores customer demographics, employment characteristics, and financial behavior to extract meaningful patterns and support intelligent financial decision-making.

The dataset represents a simulated banking environment developed for the SYNERA project, not actual customer records obtained from CIB.

## 🎯 Project Objectives

- Understand customer demographics and financial characteristics.
- Explore income, expenses, savings, and existing debt.
- Identify relationships between customer attributes.
- Engineer meaningful financial indicators.
- Integrate customer information with financial profiles and transaction data.
- Extract actionable business insights.
- Prepare customer-level information for downstream financial behavior analysis and segmentation.

## 📊 Dataset Overview

| Metric | Value |
|---|---:|
| Bank | CIB – Bank 1 |
| Customer Records | 40,000 |
| Customer Features | 14 |
| Unique Customer IDs | 40,000 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Occupation Categories | 17 |
| Employment Categories | 7 |
| Cities | 10 |

### Dataset Features

| Feature | Description |
|---|---|
| customer_id | Unique customer identifier |
| bank_id | Bank identifier |
| age | Customer age |
| gender | Customer gender |
| monthly_income | Monthly income |
| employment_status | Employment status |
| occupation | Customer occupation |
| education | Education level |
| marital_status | Marital status |
| monthly_expenses | Monthly expenses |
| savings | Customer savings |
| existing_debt | Existing debt |
| city | Customer city |
| customer_since | Banking relationship start date |

## 🔍 Exploratory Data Analysis

The analysis covers:

**1. Demographic Analysis**
- Age distribution.
- Gender distribution.
- Education levels.
- Marital status.
- Geographic distribution.

**2. Employment Analysis**
- Employment status distribution.
- Occupational diversity.
- Relationships between employment and income.

**3. Financial Analysis**
- Monthly income distribution.
- Monthly expenses distribution.
- Customer savings distribution.
- Existing debt distribution.
- Relationships between income, expenses, savings, and debt.

**4. Statistical Analysis**
- Descriptive statistics.
- Distribution analysis.
- Skewness assessment.
- Correlation analysis.
- Outlier detection using the IQR method.

## 🧮 Financial Feature Engineering

To move beyond basic descriptive analysis, financial indicators were used to better understand customer behavior.

### Expense-to-Income Ratio

Measures the proportion of monthly income spent by a customer.

\[
\text{Expense-to-Income Ratio} =
\frac{\text{Monthly Expenses}}{\text{Monthly Income}}
\]

### Savings-to-Income Ratio

Measures savings relative to customer income.

\[
\text{Savings-to-Income Ratio} =
\frac{\text{Savings}}{\text{Monthly Income}}
\]

### Debt-to-Income Ratio

Measures existing debt relative to income.

\[
\text{Debt-to-Income Ratio} =
\frac{\text{Existing Debt}}{\text{Monthly Income}}
\]

These indicators provide a more meaningful representation of financial behavior than absolute financial values alone.

## 🔗 Financial Data Integration

The customer dataset was analyzed alongside two additional datasets within SYNERA:

| Dataset | Records | Purpose |
|---|---:|---|
| Customers | 40,000 | Demographic and customer characteristics |
| Financial Profiles | 40,000 | Financial indicators and spending patterns |
| Transactions | 2,296,086 | Actual simulated transaction behavior |

### Integration Process

- Customer records were connected using `customer_id`.
- Customer IDs were consistent across the three datasets.
- No missing values or duplicate rows were identified in the datasets.
- Financial and transaction information was aggregated at customer level where required.

### Transaction Aggregations

The following customer-level metrics were derived:

- Total Transactions
- Average Transaction Amount
- Total Credit Amount
- Total Debit Amount

These metrics help capture customer activity and spending behavior.

## 📈 Key Analytical Findings

- The customer dataset contains 40,000 unique records with no missing values or duplicate rows.
- Customers are distributed across 10 cities.
- The dataset includes 17 occupation categories and 7 employment categories.
- Financial variables exhibit right-skewed distributions, indicating that a smaller number of customers have relatively high financial values.
- Outliers were evaluated using the IQR method and retained when they represented potentially meaningful customer variation rather than automatically being removed.

## 🤖 Customer Segmentation – Downstream Analysis

The integrated customer financial dataset was also used in an exploratory K-Means segmentation experiment.

The selected feature set included:

1. Age
2. Monthly Income
3. Savings
4. Debt-to-Income Ratio
5. Total Transactions
6. Expense-to-Income Ratio

### Preprocessing

- Outlier assessment using IQR.
- Log transformations for income and debt-to-income.
- Yeo-Johnson transformation for savings.
- Feature scaling using StandardScaler.

### Model Evaluation

- K values from 2 to 10 were evaluated.
- Elbow Method (Inertia) was used.
- Silhouette Score was used to assess cluster separation.
- Four clusters were selected for exploratory business interpretation.

**Selected K-Means Silhouette Score: 0.1443**

The relatively low score indicates overlapping customer segments, so the clusters should be treated as exploratory behavioral groups rather than perfectly separated populations.

## 💡 Business Value for SYNERA

The analysis provides a foundation for intelligent banking services:

- Customer profiling and segmentation.
- Personalized financial product recommendations.
- Better understanding of customer financial capacity.
- Identification of different spending and saving behaviors.
- Data-driven loan recommendation strategies.
- Local model development within a privacy-preserving Federated Learning architecture.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Preprocessing and clustering |
| Jupyter Notebook | Interactive analysis |

## 🌐 SYNERA Federated Learning Architecture

SYNERA involves four participating banking institutions:

- Bank 1 – CIB
- Bank 2 – National Bank of Egypt
- Bank 3 – Banque Misr
- Bank 4 – Banque du Caire

Each bank maintains its own local customer data and contributes to collaborative model training without directly sharing its raw customer records.

This repository represents the analytical work for Bank 1 (CIB).

## 👩‍💻 Project Leadership

**Rahma Ashraf Ali Faragallah**

Team Leader | AI Lead & AI Developer

**Project:** SYNERA – Federated Learning for Intelligent Financial Services

---

*Transforming customer data into meaningful financial intelligence.*
