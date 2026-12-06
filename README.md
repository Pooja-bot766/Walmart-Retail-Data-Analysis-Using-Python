# Walmart Retail Data Analysis Using Python 📊

## 📌 Project Overview

This project focuses on analyzing Walmart retail sales data using Python. The main objective is to understand sales performance, identify top-selling products, compare store performance, and explore product categories and inventory details.

The project follows a beginner-friendly data analysis process, including data loading, data cleaning, exploratory data analysis (EDA), and data visualization.

## 🎯 Project Objectives

- Understand and explore the retail dataset.
- Identify and handle missing values and duplicate records.
- Analyze overall sales and gross profit.
- Compare sales performance across different stores.
- Identify top-performing products and categories.
- Analyze monthly sales trends.
- Explore promotion types and inventory details.
- Present findings through simple visualizations.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data cleaning and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Development environment

## 📂 Dataset Information

The dataset contains Walmart retail sales information with 2,754 original records and 17 columns.

**Key columns include:**

| Column | Description |
|---|---|
| Date | Date of sales |
| Store_ID | Store identification |
| Product_ID | Product identification |
| Product_Name | Name of the product |
| Category | Product category |
| Quantity_Sold | Number of units sold |
| Unit_Price | Price per unit |
| Unit_Cost | Cost per unit |
| Discount_Rate | Discount applied |
| Promotion_Type | Type of promotion |
| Sales_Revenue | Total sales revenue |
| Gross_Profit | Gross profit |
| Beginning_Inventory | Opening stock |
| Received_Quantity | Stock received |
| Ending_Inventory | Remaining stock |

## 🔍 Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Displayed the first few records.
- Checked dataset dimensions and column names.

### 2. Data Understanding
- Checked data types using `info()`.
- Generated statistical summaries using `describe()`.
- Identified missing values using `isnull()`.
- Checked duplicate records.

### 3. Data Cleaning
- Removed duplicate records.
- Handled missing values.
- Standardized missing product and category information.
- Converted the date column into datetime format.
- Calculated missing sales and profit values using available columns.

### 4. Exploratory Data Analysis (EDA)
- Analyzed total sales revenue and gross profit.
- Studied category-wise sales.
- Compared store-wise sales performance.
- Identified the top 10 products by sales.
- Examined monthly sales trends.
- Analyzed sales across promotion types.
- Explored damaged, expired, and remaining inventory.

### 5. Data Visualization

Created charts using Matplotlib to understand:

- Sales by product category.
- Sales by store.
- Top 10 products by sales.
- Monthly sales trends.
- Sales by promotion type.

## 📈 Key Business Questions

1. Which product category generates the highest sales?
2. Which store performs best in terms of revenue?
3. What are the top 10 products by sales?
4. How do sales change month by month?
5. Which promotion types have the highest sales?
6. How much inventory is damaged or expired?

## 📁 Project Structure

```text
Walmart-Retail-Data-Analysis/
│
├── Walmart_Retail_Data.csv
│
├── Walmart_Retail_Data_Analysis_Beginner.ipynb
│
└── README.md
```

## ⚙️ How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Walmart_Retail_Data_Analysis_Beginner.ipynb`.

**Step 5:** Run all cells to perform the analysis and view the results.

## 💡 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation
- Statistical Analysis
- Data Visualization
- Business Insights

## 📝 Conclusion

This project helped me develop practical experience in Python-based data analysis. By exploring Walmart retail sales data, I learned how to clean datasets, perform basic exploratory analysis, calculate important sales metrics, and create visualizations to understand business performance.

It strengthened my understanding of Pandas, NumPy, and Matplotlib and provided hands-on experience with the data analysis process.

---

**Project Category:** Data Analytics  
**Level:** Beginner  
**Author:** Pooja Shree N
