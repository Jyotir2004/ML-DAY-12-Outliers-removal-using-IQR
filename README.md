📘 ML DAY 12 – Outlier Removal Using IQR Method
📌 Project Overview

This project is part of my Machine Learning learning journey. On Day 12, I focused on detecting and removing outliers using the Interquartile Range (IQR) method. Outliers can significantly affect statistical analysis and machine learning model performance, so handling them properly is an essential data preprocessing step.

🎯 Objectives

Understand quartiles and the concept of IQR

Identify outliers using statistical boundaries

Remove extreme values from the dataset

Compare data distribution before and after treatment

Improve dataset quality for model building

📊 What is IQR?

The Interquartile Range (IQR) measures statistical dispersion and is calculated as:

IQR = Q3 - Q1


Where:

Q1 = 25th percentile

Q3 = 75th percentile

Outliers are defined as values outside the range:

Lower Bound = Q1 - 1.5 * IQR  
Upper Bound = Q3 + 1.5 * IQR

🛠️ Technologies Used

Python

NumPy

Pandas

Matplotlib

Seaborn

📊 Workflow
1️⃣ Data Loading & Exploration

Import dataset

Check summary statistics

Visualize distribution

2️⃣ Outlier Detection Using IQR

Calculate Q1 and Q3

Compute IQR

Determine lower and upper bounds

3️⃣ Outlier Removal

Filter values outside defined bounds

Create a cleaned dataset

4️⃣ Visualization & Comparison

Boxplots before removal

Boxplots after removal

Distribution comparison

📈 Key Insights

Outliers can skew mean and variance

IQR method is robust for skewed data

Removing outliers improves data consistency

Clean datasets lead to better ML performance
