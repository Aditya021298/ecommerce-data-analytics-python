# E-commerce Data Analytics Project

## Project Overview

This project analyzes an e-commerce sales transaction dataset using Python. The goal is to clean the data, perform exploratory data analysis, create visualizations, and generate business insights that can support management decision-making.

The analysis focuses on sales performance, profitability, customer behavior, regional performance, product category performance, monthly sales trends, and outlier detection.

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
  
## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Insights Generation
- Pandas
- Matplotlib
- Seaborn
- Git & GitHub
  
## Dataset

The dataset contains e-commerce order-level information including:

- Order ID
- Order Date
- Region
- Product Category
- Sales
- Profit
- Quantity
- Customer Age
- Customer Rating

## Project Files

```text
ecommerce-github-project/
├── ecommerce_analysis_Project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── DT_1B.csv
└── outputs/
    ├── cleaned_ecommerce_data.csv
    └── business_insights.txt
```

## Problem Statement

An e-commerce company has provided a sales transaction dataset containing order details, customer information, product categories, regional performance, sales, profit, quantity, customer age, and customer rating.

The dataset is not fully clean because it contains missing values and possible inconsistencies. The task is to clean the dataset, perform exploratory data analysis, create visualizations, and generate useful business insights for management decision-making.

## Objective

The objective of this project is to use Python, pandas, matplotlib, and seaborn to:

- Clean and prepare the dataset
- Handle missing values
- Analyze sales and profitability
- Study customer behavior
- Create meaningful visualizations
- Identify outliers and trends
- Generate business insights and recommendations

## Key Analysis Performed

- Data loading and initial exploration
- Missing value checking and handling
- Duplicate record checking
- Date conversion
- Numerical field validation
- Sales performance analysis
- Profitability analysis by region and product category
- Customer behavior analysis
- Monthly sales trend analysis
- Correlation analysis
- Outlier detection using box plots

## Visualizations Included

- Sales distribution histogram
- Total sales by region bar chart
- Total sales by product category bar chart
- Sales vs profit scatter plot
- Correlation heatmap
- Sales outlier box plot
- Profit outlier box plot
- Monthly sales trend chart

## Business Insights

- Sales performance differs across regions and product categories.
- The top-performing region can be studied to understand successful sales strategies.
- Low-performing regions may need stronger marketing, improved customer engagement, or better product availability.
- The most profitable product category should be prioritized in business planning.
- High sales with low or negative profit should be investigated for pricing, discount, or cost issues.
- Customer ratings can help identify satisfaction levels and service improvement areas.
- Monthly sales trends can support inventory planning and marketing decisions.
- Outliers in sales and profit may represent special transactions, errors, or important business events.

## Business Impact

- Helps identify top-performing regions and product categories.
- Supports better inventory and stock planning.
- Helps detect underperforming areas that require improvement.
- Supports pricing and discount-related decision-making.
- Helps understand customer behavior and satisfaction.
- Converts raw transaction data into business-ready insights.

## How To Run This Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook ecommerce_analysis_Project.ipynb
```

4. Run the notebook cells from top to bottom.

## Conclusion

This project demonstrates how pandas, matplotlib, and seaborn can be used to clean, analyze, and visualize e-commerce business data. The analysis helps identify sales patterns, profitability trends, customer behavior, and business improvement opportunities.

