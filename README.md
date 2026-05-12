# 📦 Pakistan E-Commerce: Advanced Statistical Analysis

## 📌 Project Overview
This project performs an Exploratory Data Analysis (EDA) and statistical refinement on Pakistan's largest e-commerce dataset (500,000+ records).

## 🛠️ Data Engineering & Cleaning
* **Initial Purge:** Cleaned the dataset from ~1M rows down to ~584k valid records by removing null-heavy rows and columns.
* **Feature Selection:** Identified that the `sales_commission_code` column was 80% null after standardizing placeholder values (`\\N`, `None`, `null`), leading to its removal.
* **Data Integrity:** Handled mixed data types and standardized category names for accurate grouping.

## 🔬 Statistical Deep-Dive
* **Log Transformation:** Applied `np.log1p` to `price` and `grand_total` to handle high positive skewness and normalize distributions.
* **Outlier Management:** Used IQR filtering to isolate core consumer behavior from extreme anomalies.
* **Correlation Evolution:** Analyzed how the relationship between Price and Grand Total strengthened after log transformations and outlier removal.
* **Distribution Analysis:** Created specific plots for positive transactions (sales) vs. negative transactions (refunds/cancellations).

## 💻 Tech Stack
* Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy)
