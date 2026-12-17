# Customer Shopping Behavior Analysis

## Project Overview
This project analyzes customer shopping behavior using transactional data from 3,900 purchases across different product categories. The objective is to understand customer spending patterns, product preferences, subscription behavior, and purchasing trends to derive actionable business insights.

## Tools & Technologies
- **Python:** Data cleaning, preprocessing, exploratory data analysis, and feature engineering.
- **Pandas:** Data manipulation and analysis.
- **MySQL:** SQL queries to solve business-related questions.
- **Power BI:** Interactive dashboard development and data visualization.

## Dataset Overview
- **Total Records:** 3,900
- **Total Columns:** 18
- **Key Information:**
  - Customer demographics: Age, Gender, Location, Subscription Status.
  - Purchase details: Item Purchased, Category, Purchase Amount, Season, Size, Color.
  - Shopping behavior: Discount Applied, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type.

## Project Workflow

### 1. Data Cleaning & Exploratory Data Analysis (Python)
- Loaded and explored the dataset using Pandas.
- Used `df.info()` and `df.describe()` to understand the dataset.
- Handled 37 missing values in the Review Rating column by imputing category-wise median ratings.
- Standardized column names using snake_case.
- Created an `age_group` column.
- Created a `purchase_frequency_days` column.
- Checked redundant columns and removed `promo_code_used`.
- Connected Python with MySQL and loaded the cleaned dataset.

### 2. SQL Business Analysis (MySQL)
Performed SQL analysis to answer 10 business questions:

1. Revenue by Gender.
2. High-Spending Discount Users.
3. Top 5 Products by Rating.
4. Shipping Type Comparison.
5. Subscribers vs. Non-Subscribers.
6. Discount-Dependent Products.
7. Customer Segmentation (New, Returning, and Loyal).
8. Top 3 Products per Category.
9. Repeat Buyers & Subscriptions.
10. Revenue by Age Group.

### 3. Power BI Dashboard
Developed an interactive Customer Behaviour Dashboard featuring:

- Total Number of Customers.
- Average Purchase Amount.
- Average Review Rating.
- Customer Subscription Status.
- Revenue by Product Category.
- Sales by Product Category.
- Revenue by Age Group.
- Sales by Age Group.

**Interactive Filters:**
- Subscription Status
- Gender
- Product Category
- Shipping Type

## Key Findings
- Total customers: 3.9K.
- Average purchase amount: $59.76.
- Average review rating: 3.75.
- 73% of customers are non-subscribers, while 27% are subscribers.
- Clothing generates the highest revenue and sales among the displayed product categories.
- Young Adults contribute the highest revenue among the age groups.

## Business Recommendations
- **Boost Subscriptions:** Promote exclusive benefits to encourage subscription adoption.
- **Customer Loyalty:** Introduce rewards for repeat customers to strengthen retention.
- **Discount Strategy:** Review discount policies to balance sales growth and profitability.
- **Product Positioning:** Promote highly rated and popular products.
- **Targeted Marketing:** Focus marketing campaigns on high-revenue customer segments.


## Conclusion
This project demonstrates an end-to-end data analysis workflow, from data cleaning and exploratory analysis in Python to business analysis using MySQL and interactive visualization in Power BI. The insights help understand customer purchasing behavior and support data-driven business decisions.

## Author
Your Name

**GitHub:** [Your GitHub Profile](https://github.com/yourusername)
