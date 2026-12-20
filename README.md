# Exploratory Data Analysis on Retail Sales

**OASIS INFOBYTE Data Analytics Internship | Level 1 – Task 1**

An exploratory data analysis project investigating retail sales trends, customer purchasing behaviour, and product category performance using Python.

## Project Overview

This project explores a retail sales dataset containing 1,000 transactions recorded between January 2023 and January 2024.

The purpose is to understand sales patterns, identify customer purchasing trends, compare product category performance, and extract useful business insights through data analysis and visualization.

## Objectives

- Analyze monthly and quarterly revenue trends.
- Explore customer demographics and purchasing behaviour.
- Compare sales performance across product categories.
- Examine relationships between numerical variables.
- Identify patterns and develop data-driven business recommendations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset contains 1,000 transactions and 9 original columns:

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Date | Transaction date |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Beauty, Clothing, or Electronics |
| Quantity | Number of units purchased |
| Price per Unit | Price of one unit |
| Total Amount | Total transaction revenue |

## Analysis Performed

1. Data loading and initial inspection.
2. Data quality assessment and validation.
3. Date conversion and feature engineering.
4. Descriptive statistical analysis.
5. Monthly and quarterly revenue analysis.
6. Customer age-group and gender analysis.
7. Product category revenue and quantity comparison.
8. Correlation analysis and data visualization.

## Key Findings

- **Data Quality:** No missing values, duplicate records, or inconsistent transaction totals were found.
- **Revenue Concentration:** Transactions at price points of 300 and 500 account for 39.6% of transactions but contribute 88.4% of total revenue.
- **Category Performance:** Electronics generates slightly more revenue than Clothing, while Clothing records the highest quantity sold.
- **Customer Demographics:** The 46–55 age group has the highest transaction count.
- **Sales Trends:** May 2023 records the highest monthly revenue, while Q4 is the strongest quarter.
- **Correlation:** Price per Unit has a stronger positive relationship with Total Amount (0.85) than Quantity (0.37).

## Business Recommendations

- Investigate opportunities to increase the average transaction value in the Clothing category.
- Study the factors behind May's high revenue and September's lower performance.
- Consider targeted loyalty campaigns for the 46–55 age group while continuing to serve other customer segments.
- Collect additional information such as product names, unit costs, customer purchase history, and promotional details for deeper analysis.

## Project Structure

```text
OIBSIP/
└── DataAnalytics-L1-EDARetailSales/
    ├── data/
    │   └── retail_sales_dataset.csv
    ├── Retail_Sales_EDA.ipynb
    └── .gitignore
```

## How to Run

1. Clone this repository.
2. Open the project folder.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Retail_Sales_EDA.ipynb` and run the cells.

## Limitations

- The dataset does not contain cost or profit-margin information; therefore, the analysis focuses on revenue rather than profit.
- Individual product names are unavailable, so product-level rankings cannot be performed.
- Each customer appears only once, preventing repeat-purchase analysis.
- The dataset covers approximately one year, so long-term seasonality cannot be established.
- The dataset does not specify a currency.

## Conclusion

This project demonstrates how exploratory data analysis can transform raw retail transaction data into meaningful insights.

Through data inspection, statistical analysis, visualization, and interpretation, the project identifies important revenue patterns, customer trends, and category-level performance.

**Internship:** OASIS INFOBYTE – Data Analytics Internship  
**Task:** Level 1, Task 1 – EDA on Retail Sales