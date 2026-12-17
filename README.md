# Retail Sales Data Analysis – Exploratory Data Analysis (EDA)

## 1. Introduction

Retail businesses generate large amounts of data through daily transactions. Analysing this data helps businesses understand customer purchasing behaviour, identify popular products, monitor sales performance and make better business decisions.

This project focuses on performing Exploratory Data Analysis (EDA) on retail sales data using Python. The analysis examines sales trends, customer demographics, product performance, category-wise revenue and payment preferences. Different statistical techniques and data visualisations are used to identify meaningful patterns and insights.

This project is completed as part of the **Oasis Infobyte Data Analytics Internship – Level 1, Task 1**.

## 2. Abstract

The primary objective of this project is to analyse retail sales data and identify important patterns in business performance and customer behaviour. The dataset contains information about customer details, transaction dates, products, product categories, quantities, prices, discounts and sales revenue.

Python libraries such as Pandas, NumPy, Matplotlib and Seaborn are used for data processing, statistical analysis and visualisation. The analysis includes monthly and quarterly sales trends, customer age and gender distribution, top-selling products, category-wise revenue and correlation among numerical variables.

The findings help understand which products and categories contribute significantly to revenue, how sales change over time and how customer characteristics relate to purchasing patterns. Finally, the project provides practical recommendations that may help retailers improve their sales strategies and business performance.

## 3. Objectives

- To load, inspect and understand the retail sales dataset.
- To identify missing values and examine data types.
- To calculate descriptive statistics such as mean, median, mode and standard deviation.
- To analyse monthly and quarterly sales trends.
- To examine customer distribution by age group and gender.
- To identify the top 10 best-selling products.
- To compare revenue across different product categories.
- To examine correlations among numerical variables.
- To generate meaningful business insights and recommendations.

## 4. Dataset Description

The dataset used in this project contains 1,200 transaction records and 12 columns.

**Note:** This is a synthetic sample dataset created for analytical practice. It does not represent actual transactions from a retail company.

### Dataset Variables

| Column | Description |
|---|---|
| Order ID | Unique identification number for each transaction |
| Order Date | Date of the transaction |
| Customer ID | Unique customer identification |
| Customer Age | Age of the customer |
| Gender | Gender of the customer |
| Product | Name of the purchased product |
| Category | Product category |
| Quantity | Number of units purchased |
| Unit Price | Price per unit |
| Discount | Discount applied to the transaction |
| Sales | Total sales value |
| Payment Method | Method used for payment |

## 5. Tools and Technologies Used

- **Python:** Main programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical calculations.
- **Matplotlib:** Data visualisation.
- **Seaborn:** Statistical visualisation.
- **Google Colab / Jupyter Notebook:** Coding and analysis environment.

## 6. Methodology

The project follows these major steps:

1. **Data Loading:** Importing the retail sales dataset into Python using Pandas.
2. **Data Inspection:** Checking the number of rows and columns, data types and missing values.
3. **Descriptive Statistics:** Calculating mean, median, mode and standard deviation for numerical variables.
4. **Data Preparation:** Converting date fields where necessary and creating additional analytical variables such as month, quarter and age groups.
5. **Exploratory Data Analysis:** Analysing sales performance, customer demographics and product preferences.
6. **Data Visualisation:** Creating charts to present the findings clearly.
7. **Business Interpretation:** Explaining the patterns observed in each visualisation.
8. **Recommendations:** Suggesting practical measures based on the analysis.

## 7. Data Visualisation and Interpretation

### 7.1 Monthly Sales Trend

**Code:**

df["Month"] = df["Order Date"].dt.to_period("M")

monthly_sales = df.groupby("Month")["Sales"].sum()

plt.figure(figsize=(12, 5))
monthly_sales.plot(kind="line", marker="o")

plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Total Sales")
plt.xticks(rotation=45)
plt.grid(True)
plt.tight_layout()
plt.show()
     

<img width="1190" height="490" alt="image" src="https://github.com/user-attachments/assets/765f89bf-1a23-48fb-ade0-3adc095f3b10" />

**Explanation:**

The monthly sales trend illustrates how total revenue changes over the selected months. It helps identify periods of relatively high and low sales activity. Retailers can use this information to understand seasonal patterns, plan inventory and design promotional campaigns during weaker sales periods.The graph shows monthly sales fluctuations throughout 2024. Sales reached their highest level in October and lowest in January, indicating variations in monthly business performance.

### 7.2 Quarterly Sales Analysis

**Code:**

df["Quarter"] = df["Order Date"].dt.to_period("Q")

quarterly_sales = df.groupby("Quarter")["Sales"].sum()

plt.figure(figsize=(10, 5))
quarterly_sales.plot(kind="line", marker="o")

plt.title("Quarterly Sales Trend")
plt.xlabel("Quarter")
plt.ylabel("Total Sales")
plt.grid(True)
plt.tight_layout()
plt.show()

<img width="989" height="490" alt="image" src="https://github.com/user-attachments/assets/22895bb5-f9a2-4d9b-b169-2ebdb856e0e0" />

**Explanation:**

The quarterly sales chart compares total revenue across different quarters. It provides a broader understanding of business performance over time and helps identify which quarter contributes more towards overall sales. This information can support quarterly planning and performance evaluation. The graph shows quarterly sales performance in 2024. Sales were highest in Q2, declined in Q3, and increased slightly in Q4, indicating fluctuations in quarterly business performance.

### 7.3 Customer Age Group Distribution

**Code:**

df["Age Group"] = pd.cut(
    df["Customer Age"],
    bins=[0, 20, 30, 40, 50, 60, 100],
    labels=["Below 20", "21-30", "31-40",
            "41-50", "51-60", "Above 60"]
)

age_distribution = df["Age Group"].value_counts().sort_index()

plt.figure(figsize=(9, 5))
age_distribution.plot(kind="bar")

plt.title("Customer Age Group Distribution")
plt.xlabel("Age Group")
plt.ylabel("Number of Customers")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

<img width="889" height="490" alt="image" src="https://github.com/user-attachments/assets/9cd3fdaa-0718-47e0-8c35-217278e698d8" />

**Explanation:**

The age group analysis categorises customers into different age brackets to understand the distribution of buyers. It helps identify the customer age groups that contribute most to retail transactions. Businesses can use this information to develop suitable marketing strategies and product promotions for different customer segments. The graph shows the distribution of customers across different age groups. Customers aged **21–30 and 41–50** form the largest groups, while those below 20 represent the smallest customer segment.

### 7.4 Gender-wise Customer Distribution

**Code:**

gender_count = df["Gender"].value_counts()

plt.figure(figsize=(6, 6))
plt.pie(
    gender_count,
    labels=gender_count.index,
    autopct="%1.1f%%",
    startangle=90
)

plt.title("Customer Gender Distribution")
plt.show()
     

<img width="508" height="504" alt="image" src="https://github.com/user-attachments/assets/8ce6978f-c7cf-4af7-8771-a9a41664527b" />

**Explanation:**

This visualisation presents the distribution of customers by gender. It helps examine the composition of the customer base and identify differences in purchasing participation. Such information may help retailers understand their customer segments and plan more targeted marketing activities. The graph shows the gender distribution of customers. **Female customers represent the largest share (50.2%)**, followed by males (46.3%), while other customers account for 3.5%.

### 7.5 Top 10 Best-Selling Products

**Code:**

top_products = (
    df.groupby("Product")["Quantity"]
    .sum()
    .sort_values(ascending=False)
    .head(10)
)

plt.figure(figsize=(10, 6))
top_products.sort_values().plot(kind="barh")

plt.title("Top 10 Best-Selling Products")
plt.xlabel("Total Quantity Sold")
plt.ylabel("Product")
plt.tight_layout()
plt.show()

print(top_products)
     
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/470680de-d210-4105-9761-2be76737e490" />

**Explanation:**

The chart highlights the ten products with the highest total quantity sold. It helps identify products that are popular among customers. Retailers can use this information to maintain sufficient stock, improve product availability and focus on products with strong customer demand. The graph shows the top 10 best-selling products based on total quantity sold. Shampoo ranks first, followed by Power Bank and Coffee Mug, while Hoodie has the lowest sales among the top 10 products. 

### 7.6 Revenue by Product Category

**Code:**

category_revenue = (
    df.groupby("Category")["Sales"]
    .sum()
    .sort_values(ascending=False)
)

plt.figure(figsize=(9, 5))
category_revenue.plot(kind="bar")

plt.title("Revenue by Product Category")
plt.xlabel("Product Category")
plt.ylabel("Total Revenue")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

print(category_revenue)
     

<img width="889" height="489" alt="image" src="https://github.com/user-attachments/assets/70ff6d81-5d8d-4391-88ec-357457288b9f" />

**Explanation:**

The category-wise revenue chart compares the contribution of different product categories to total sales. It helps identify the categories generating relatively higher revenue and those requiring additional attention. Businesses can use these insights to improve product positioning and category-level sales strategies. The graph shows revenue generated by different product categories. Clothing generates the highest revenue, followed by Electronics, while Beauty contributes the lowest revenue. This indicates that Clothing is the strongest revenue-generating category.

### 7.7 Correlation Heatmap

**Code:**

correlation = df.select_dtypes(
    include=np.number
).corr()

plt.figure(figsize=(9, 6))

sns.heatmap(
    correlation,
    annot=True,
    cmap="coolwarm",
    fmt=".2f"
)

plt.title("Correlation Matrix of Numerical Variables")
plt.tight_layout()
plt.show()
     


<img width="820" height="590" alt="image" src="https://github.com/user-attachments/assets/eeb0c3b4-8ca3-4d19-b9f7-dbb506883e9e" />

**Explanation:**

The correlation heatmap illustrates the relationship between numerical variables such as customer age, quantity, unit price, discount and sales. Correlation values help identify positive and negative associations between variables. However, correlation does not necessarily indicate a cause-and-effect relationship. The heatmap shows relationships between numerical variables. **Sales has a stronger positive correlation with Unit Price (0.69) and Quantity (0.55)**, while Customer Age and Discount show very weak correlations with Sales.

### 7.8 Revenue by Payment Method

**Code:**

payment_sales = df.groupby("Payment Method")["Sales"].sum()

plt.figure(figsize=(8, 5))
payment_sales.plot(kind="bar")

plt.title("Sales by Payment Method")
plt.xlabel("Payment Method")
plt.ylabel("Total Sales")
plt.xticks(rotation=30)
plt.tight_layout()
plt.show()

print(payment_sales)
     

<img width="790" height="490" alt="image" src="https://github.com/user-attachments/assets/8a6995a0-f657-474e-8869-84375e2d3d15" />

**Explanation:**

This chart compares total revenue generated through different payment methods. It provides an overview of customer payment preferences based on transaction revenue. Retailers can use this information to understand payment patterns and ensure convenient payment options are available to customers. The graph shows total sales by payment method. UPI generates the highest sales, followed by Debit Card and Credit Card, while Cash records the lowest sales. This indicates a strong preference for UPI transactions.

## 8. Key Findings

The exploratory analysis helps identify several important aspects of retail performance:

- Monthly and quarterly sales visualisations provide an overview of changes in revenue over time.
- Customer age group analysis helps identify the distribution of buyers across age categories.
- Gender-wise analysis provides an overview of customer composition.
- The top-selling products analysis identifies products with relatively higher sales quantities.
- Category-wise revenue comparison highlights the contribution of different product categories.
- The correlation heatmap helps examine relationships among numerical variables.
- Payment method analysis provides insights into transaction preferences.

The exact values and rankings should be interpreted from the generated charts and statistical outputs.

## 9. Business Recommendations

Based on the analytical framework, the following recommendations can be considered:

1. **Inventory Management:** Retailers should maintain adequate stock of products with higher sales quantities to avoid stock shortages.
2. **Targeted Marketing:** Marketing campaigns can be designed according to customer age groups and observed purchasing patterns.
3. **Category Improvement:** Categories generating relatively lower revenue can be reviewed to identify opportunities for better pricing, promotion or product selection.
4. **Sales Planning:** Monthly and quarterly sales trends can help businesses plan promotional activities and inventory requirements.
5. **Payment Convenience:** Retailers should provide convenient payment options based on observed customer preferences.
6. **Discount Evaluation:** Businesses should regularly examine discount patterns and their relationship with sales performance.

## 10. Limitations of the Study

- The dataset is synthetic and is intended for practice rather than representing an actual retail business.
- The analysis is based on a limited number of transaction records.
- The findings may not represent the behaviour of all retail customers.
- Correlation analysis identifies associations but cannot establish causality.
- The analysis does not include external factors such as competitor pricing, market conditions or customer income.

## 11. Conclusion

This project demonstrates how Exploratory Data Analysis can be used to understand retail sales performance and customer purchasing behaviour. Using Python and its data analysis libraries, the study examines sales trends, customer demographics, product performance, category-wise revenue and payment preferences.

The visualisations and statistical analysis provide a structured understanding of the dataset and demonstrate how data-driven insights can support business decision-making. Overall, this project helped develop practical knowledge of data cleaning, statistical analysis, data visualisation and business interpretation using Python.

## 12. Project Structure

```text
OIBSIP/
│
└── DataAnalytics-L1-EDARetailSales/
    │
    ├── OIBSIP_Retail_Sales_EDA.ipynb
    ├── retail_sales_sample_dataset.csv
    ├── README.md
    │
    └── preview_graphs/
        ├── 01_monthly_sales.png
        ├── 02_quarterly_sales.png
        ├── 03_age_groups.png
        ├── 04_top_products.png
        ├── 05_category_revenue.png
        ├── 06_correlation_heatmap.png
        ├── 07_payment_revenue.png
        └── 08_gender_distribution.png
```

## 14. Internship Information

**Internship Provider:** Oasis Infobyte  
**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Task 1 – Exploratory Data Analysis on Retail Sales Data  

## 15. Author
Subhrajit Sinha


