Data Loading, Cleaning and First Exploration

1. Dataset Overview

* Dataset name:sales_data_sample.csv
* Number of rows:2823
* Number of columns:25
* Libraries used:pandas,matplotlib

2. Data Inspection

* Dataset shape and column names were checked.
* Data types were inspected.
* Missing values were identified.
* Duplicate rows were checked.

3. Data Cleaning

* Identified missing values in ADDRESSLINE2, STATE, and POSTALCODE columns.
* Filled missing values in these columns with "Unknown".
* ORDERDATE column was converted from object to datetime format.
* Checked duplicate rows. No duplicate rows were found.

4. Summary Statistics

* Used describe() to generate summary statistics for numerical columns.
* Analyzed minimum, maximum, mean and median SALES values. min:482, max:14082, mean:3553, median=3184
* Used value_counts() to analyze:
    * STATUS
    * YEAR_ID
    * PRODUCTLINE

5. Initial Business Insights

1. Yearly Sales Analysis: The highest total sales were recorded in 2004. Sales increased by 34% in 2004 compared to 2003. However, sales decreased by 62% in 2005 compared to 2004.
2. Order Count by Year: The highest number of orders was recorded in 2004, with 1,345 orders. In comparison, 2003 had fewer orders, while 2005 had 478 orders.
3. Product Line Analysis: Classic Cars had the highest share of total sales, accounting for approximately 39%. Trains had the lowest share, with approximately 2%.
4. Order Status Analysis: Shipped was the most common order status, representing approximately 92% of all orders. Disputed was the least common status, accounting for approximately 0.4%.

6. Visualizations

* Histogram of SALES.
* Bar chart showing order count by YEAR_ID.
* Bar chart showing the top 5 countries by order count.

7. Export

* Exported the cleaned dataset as a new CSV file. 