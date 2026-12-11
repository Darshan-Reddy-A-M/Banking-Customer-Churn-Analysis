# Banking Customer Churn Analysis

## Project Overview

An end-to-end data analytics project focused on analyzing banking customer churn, identifying customer risk factors and exploring customer retention strategies using Python, SQL Server and Power BI.

## Business Objectives

- Analyze customer churn and retention patterns.
- Identify factors associated with customer churn.
- Segment customers based on demographics and banking behavior.
- Classify customers into different risk categories.
- Provide actionable insights for customer retention.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook
- Microsoft SQL Server
- SQLAlchemy and PyODBC
- Microsoft Power BI
- DAX

## Dataset

The dataset contains 10,000 customer records with 18 original attributes, including:

- Customer ID
- Age and Gender
- Geography
- Credit Score
- Account Balance
- Estimated Salary
- Customer Tenure
- Number of Products
- Customer Activity Status
- Complaint Status
- Churn Status

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature engineering and customer segmentation
5. SQL database integration
6. KPI calculation and risk classification
7. Interactive Power BI visualization
8. Business insights and recommendations

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Customers | 10,000 |
| Churned Customers | 2,038 |
| Retained Customers | 7,962 |
| Churn Rate | 20.38% |
| Retention Rate | 79.62% |

## Dashboard Pages

### Executive Risk Overview

Provides an overview of customer churn, retention, account balances and customer risk distribution.

### Customer Churn Drivers

Analyzes churn across geographical regions, age groups, customer activity and product usage.

### Risk and Retention Strategy

Classifies customers into low-, medium- and high-risk categories using a rule-based scoring system.

## Key Insights

- Germany recorded the highest churn rate at approximately 32.44%.
- Inactive customers exhibited higher churn rates than active customers.
- Customers holding two banking products exhibited relatively low churn rates.
- Customer complaints were strongly associated with historical churn.
- Customer segmentation can support targeted retention initiatives.

## Business Recommendations

- Improve customer complaint resolution.
- Increase engagement with inactive customers.
- Investigate regions with higher churn rates.
- Develop targeted customer retention strategies.

## Repository Structure

```text
Banking-Customer-Churn-Analysis/
├── Customer-Churn-Records.csv
├── banking_analysis_data.ipynb
├── bank_churn_analysis_1.sql
├── Banking_churn_analysis.pbix
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook and review the analysis.
4. Configure the SQL Server connection.
5. Execute the SQL analysis script.
6. Open the PBIX file in Power BI Desktop.
7. Configure the data source and refresh the report.

## Limitations

The risk classification is rule-based and is not a trained machine learning prediction model. Risk factors and scoring thresholds require further validation before operational use.

## Learning Outcomes

- Exploratory data analysis
- Data cleaning and feature engineering
- SQL-based business analytics
- Customer segmentation
- Power BI dashboard development
- Business intelligence and data storytelling

## Acknowledgements

This repository is based on an existing GitHub reference project studied for educational purposes and Data Analyst interview preparation. Credit belongs to the original project creator and dataset provider.
