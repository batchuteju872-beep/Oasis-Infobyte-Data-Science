# Customer Segmentation Using K-Means Clustering

## Project Overview
This project focuses on **Unsupervised Machine Learning** to perform customer segmentation for an e-commerce/retail dataset (`ifood_df.csv`). By analyzing customer demographics and purchasing behaviors, we group the customer base into distinct segments. These clusters allow businesses to optimize their marketing strategies, improve customer retention, and maximize revenue.

---

## Dataset Features
The dataset contains information on 2,205 customers with no missing values. The primary features engineered and utilized for clustering include:
* **Income:** Annual income of the customer.
* **TotalSpent:** A custom-engineered feature summing up expenditures across all product categories (Wines, Fruits, Meat, Fish, Sweet products, and Gold).

---

## Project Workflow & Implementation

### 1. Data Loading & Cleaning
* Imported data using `pandas`.
* Verified data structural integrity using `df.info()` and checked for missing values with `df.isnull().sum()` (confirmed 0 null entries).

### 2. Feature Engineering
* Created a unified `TotalSpent` metric by aggregating all columns starting with the prefix `Mnt`.

### 3. Machine Learning Model
* Implemented the **K-Means Clustering** algorithm from `sklearn.cluster`.
* Configured the model to segment the data into **4 distinct clusters** based on `Income` and `TotalSpent`.

---

## Visualizations & Results

### Final Model Output
The K-Means algorithm successfully color-coded and mapped the customer base into 4 clearly defined behavioral segments:
