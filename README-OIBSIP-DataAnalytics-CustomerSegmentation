# Customer Segmentation Using RFM Analysis and K-Means

## Project Overview

This project focuses on analyzing customer purchasing behavior and identifying customer segments using the UCI Online Retail dataset.

The main goal is to understand customer behavior, identify valuable customer groups, and generate business insights that can help improve customer retention and marketing strategies.

## Dataset

The project uses the [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail), which contains transactions from a UK-based online retail store.

The dataset includes the following variables:

- `InvoiceNo`: Invoice number
- `StockCode`: Product code
- `Description`: Product description
- `Quantity`: Number of items purchased
- `InvoiceDate`: Transaction date and time
- `UnitPrice`: Price per unit
- `CustomerID`: Customer identification number
- `Country`: Customer's country

**Dataset Sources:**
- Kaggle - E-Commerce Data
- UCI Machine Learning Repository - Online Retail

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub
- Jupyter Notebook

## Project Workflow

### 1. Data Exploration

- Inspected the dataset structure and data types.
- Checked missing values and duplicate records.
- Explored the main variables and their distributions.

### 2. Data Cleaning

- Removed duplicate records.
- Removed transactions without `CustomerID`.
- Converted `InvoiceDate` into datetime format.
- Identified and removed cancelled transactions.
- Investigated unusually large purchases and their cancellations.
- Removed zero-price transactions.
- Removed non-product transaction codes such as postage and bank charges.

After data cleaning, the dataset contained **391,151 transaction records**.

### 3. Exploratory Data Analysis (EDA)

- Examined numerical variable distributions.
- Used histograms and boxplots to investigate outliers.
- Explored correlations between numerical variables.

### 4. RFM Analysis

Created three customer-level metrics:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How many unique invoices a customer had.
- **Monetary:** Total spending of a customer.

The final RFM dataset contained **4,333 customers**.

### 5. Data Transformation

- Applied log transformation to reduce right-skewness.
- Used `StandardScaler` to standardize the RFM variables.

### 6. K-Means Clustering

- Tested different cluster numbers from 2 to 10.
- Compared inertia and silhouette scores.
- Evaluated 3, 4, and 5 clusters.
- Selected 5 clusters to achieve more useful business segmentation.

### 7. Customer Segmentation

The final model identified five customer segments:

| Customer Segment | Number of Customers | Percentage |
|---|---:|---:|
| Lost | 1,203 | 27.8% |
| At Risk | 1,026 | 23.7% |
| Loyal Regulars | 952 | 22.0% |
| Recent Low-Value | 834 | 19.2% |
| VIP | 318 | 7.3% |
| **Total** | **4,333** | **100%** |

## Key Findings

- Lost customers represent the largest segment of the customer base.
- VIP customers represent only 7.3% of customers but have the highest average purchase frequency and monetary value.
- Loyal Regular customers are an important group with relatively recent and frequent purchases.
- Lost and At Risk customers together represent more than half of the identified customer base.
- Different customer groups require different marketing and retention strategies.

## Business Recommendations

- **VIP:** Focus on retaining VIP customers through personalized offers and loyalty programs.
- **Loyal Regulars:** Encourage customers to increase their spending and purchase frequency.
- **Lost:** Develop reactivation campaigns to win back inactive customers.
- **Recent Low-Value:** Encourage repeat purchases and increase customer spending.
- **At Risk:** Prioritize these customers with targeted communication and special offers.

## Limitations

- Approximately 25% of the original records had missing `CustomerID` values and were excluded.
- The analysis is based on historical transaction data.
- Five clusters were selected for business interpretability, although four clusters had a slightly higher silhouette score.
- The customer segments represent patterns in this dataset and do not guarantee future customer behavior.

## Conclusion

This project demonstrates how RFM analysis and K-Means clustering can be used to identify different customer groups based on purchasing behavior.

The results provide a clearer understanding of customer value and purchasing patterns. They can also help businesses develop more targeted marketing strategies and improve customer retention.
