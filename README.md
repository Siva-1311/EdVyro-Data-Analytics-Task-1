# EdVyro Data Analytics – Task 1
## Data Quality and Exploratory Analysis

### Project Overview
This project focuses on auditing, cleaning, and exploring a synthetic customer churn dataset containing 3,000 unique customer records.

### Data Cleaning
- Removed 45 exact duplicate records.
- Removed 18 older records from repeated customer IDs, retaining the latest records.
- Standardized inconsistent churn values into Yes and No.
- Standardized 301 inconsistent city values.
- Standardized contract categories into Month-to-month, One year, and Two year.
- Converted monthly charges into numeric format.
- Converted date columns into datetime format.
- Flagged unusual values for review while preserving original data.
- Preserved missing values where reliable replacement information was unavailable.

### Exploratory Data Analysis
- Total customer records: 3,000
- Churned customers: 864 (28.8%)
- Non-churned customers: 2,136 (71.2%)
- Highest churn by contract: Month-to-month (37.42%)
- Highest churn by plan: Max 500 Mbps (37.85%)
- Highest churn by payment method: Cash (40.08%)
- Highest city churn: Bhubaneswar (40.83%)

### Deliverables
- Cleaned customer dataset (CSV)
- EDA summary workbook (Excel)
- Summary statistics
- Customer churn distribution chart
- Churn by contract chart
- Churn by plan chart
- Churn by payment method chart
- Cleaning log

### Tools Used
Python, Pandas, NumPy, Matplotlib, Google Colab, Microsoft Excel.

### Conclusion
The analysis identified inconsistent data formats, duplicate records, missing values, and unusual numeric values. Initial analysis showed differences in churn rates across contract types, plans, payment methods, and cities. These patterns can support further customer churn investigation.
