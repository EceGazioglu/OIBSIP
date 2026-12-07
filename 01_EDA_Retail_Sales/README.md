# OIBSIP - Retail Sales Data Analysis

Oasis Infobyte Internship Repository

## Project Overview

This project explores a retail sales dataset using Python. The main objective is to understand customer purchasing behavior, analyze sales performance, and identify patterns across product categories, age groups, and genders.

The project follows an **Exploratory Data Analysis (EDA)** approach.

## Dataset

| Property   | Details                                                  |
|------------|----------------------------------------------------------|
| Source     | [Kaggle - Retail Sales Dataset](https://www.kaggle.com/) |
| Records    | 1,000 transactions                                       |
| Customers  | 1,000 unique customers                                   |
| Features   | 9 columns                                                |
| Date range | January 2023 - January 2024                              |

The dataset contains information about transaction IDs, dates, customer demographics, product categories, quantities, unit prices, and total amounts.

> **Note:** This is a synthetic dataset.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- KaggleHub

## Analysis Process

### 1. Data Exploration and Validation
- Examined dataset structure and data types
- Checked missing values and duplicate records
- Checked unique customer and transaction IDs
- Examined date consistency and data quality

### 2. Descriptive Statistics
- Analyzed numerical variables
- Examined distributions and summary statistics
- Explored correlations between numerical variables

### 3. Sales Trends
- Analyzed monthly and quarterly revenue
- Compared sales performance across product categories
- Examined transaction counts and purchasing quantities over time
- Investigated the partial data period in January 2024

### 4. Customer Demographics
- Compared purchasing behavior by gender
- Analyzed spending patterns across age groups
- Explored age and gender interactions
- Examined product category preferences

### 5. Product Analysis
- Compared product categories by revenue and transaction volume
- Analyzed average transaction value and purchasing quantities
- Examined revenue distribution across different price levels

## Key Findings

- Products priced between 300 and 500 account for 39.6% of transactions but generate 88.4% of total revenue.
- Total revenue is mainly driven by price, not quantity.
- Electronics generates the highest total revenue, closely followed by Clothing.
- Beauty has the highest average transaction value, despite having the lowest transaction count.
- Average spending per transaction is almost identical between female and male customers.
- Average transaction value generally decreases across older age groups.
- Female customers aged 26-35 spend approximately 16% more per transaction than male customers in the same age group.
- May 2023 is the strongest month in terms of revenue.
- January 2024 contains only one day of data and is excluded from full-month trend comparisons.

## Business Insights

- The store generates more revenue from higher-priced products than from sales volume. Therefore, promotions aimed at increasing sales volume could help increase total revenue.
- Product category performance should be evaluated using both revenue and transaction volume.
- Customer segmentation by age and gender can help identify differences in purchasing behavior.
- Sales trends should be interpreted carefully when data coverage is incomplete.

## Limitations

- The dataset is synthetic and may not represent actual retail customer behavior.
- The dataset contains only one year of observations.
- Profitability cannot be evaluated because product costs are not available.
- The analysis identifies patterns and associations, not causal relationships.

## Conclusion

This project demonstrates how exploratory data analysis can be used to understand retail sales performance and customer purchasing behavior.

It also highlights the importance of data validation, appropriate comparisons, and careful interpretation when turning data into business insights.

