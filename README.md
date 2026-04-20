# Retail Sales Data Cleaning & Analysis Pipeline

## Project Overview
A real-world data analyst workflow applied to a dirty retail sales dataset containing 12,575 
transactions across 8 product categories. The project covers data cleaning, PostgreSQL integration, 
and business intelligence querying.

## Problem Statement
The raw dataset contained missing values, incorrect data types, and inconsistent formatting 
across multiple columns, making it unsuitable for analysis in its original state.

## Project Structure

~~~
retail-sales-pipeline/
│
├── data/
│   ├── retail_store_sales.csv        # Raw dirty dataset
│   └── retail_sales_clean.csv        # Cleaned dataset
│
├── notebooks/
│   └── retail_sales_pipeline.ipynb   # Full analysis notebook
│
├── .env.example                       # Environment variable template
├── .gitignore                         # Excludes .env and sensitive files
├── requirements.txt                   # Project dependencies
└── README.md
~~~

## Workflow

### Stage 1 — Data Cleaning (Pandas)
- Dropped rows where `Item` was null (unusable transactions)
- Derived missing `Price Per Unit` using `Total Spent / Quantity`
- Filled missing `Quantity` with the median value
- Recalculated missing `Total Spent` as `Price Per Unit × Quantity`
- Filled missing `Discount Applied` with `False`
- Converted `Transaction Date` from string to `datetime64`
- Fixed `Quantity` from `float64` to `int64`
- Fixed `Discount Applied` from `object` to `bool`
- Verified no string inconsistencies in categorical columns

**Result:** Reduced from 12,575 to 11,362 clean rows

### Stage 2 — PostgreSQL Integration
- Connected to PostgreSQL securely using environment variables via `python-dotenv`
- Loaded clean dataframe into `retail_sales_db` using SQLAlchemy

### Stage 3 — SQL Business Intelligence Queries
Five business questions answered using `pd.read_sql_query()`:
1. Top 5 categories by total revenue
2. Most used payment method per category
3. Monthly revenue trend (2022–2025)
4. Average order value — discounted vs non-discounted
5. Revenue comparison — Online vs In-store

## Key Findings
- **Butchers** is the top revenue-generating category at **197,426**
- **Cash** is the dominant payment method across most categories
- Revenue is stable between 2022–2024, ranging ~35,000–50,000 per month
- **July** is consistently the strongest month for revenue
- Discounts show negligible impact on average order value (**130.72** vs **129.10**)
- Online and In-store channels are well balanced (1.7% difference)

## Tools & Libraries
- Python 3, Pandas, NumPy
- PostgreSQL, SQLAlchemy, psycopg2
- Jupyter Notebook, Matplotlib, Seaborn
- python-dotenv

## Setup Instructions
1. Clone the repository
2. Install dependencies:
~~~bash
   pip install -r requirements.txt
~~~
3. Create a `.env` file based on `.env.example` and fill in your PostgreSQL credentials
4. Run the notebook from top to bottom

## Dataset Source
[Retail Store Sales — Dirty for Data Cleaning](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning) — Kaggle