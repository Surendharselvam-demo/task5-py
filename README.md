This project demonstrates how to perform data analysis on CSV files using Python, Pandas, and Matplotlib.
It includes loading data, cleaning missing values, filtering, grouping, and visualizing results.

🚀 Features

This script performs the following tasks:

✔ 1. Load CSV File

Reads a CSV file into a pandas DataFrame.

✔ 2. Display Basic Information

Shows first 5 rows

Displays summary info

Provides statistical description

✔ 3. Handle Missing Values

Detects missing values and fills numeric ones with mean.

✔ 4. Filter Data

Example: filters rows where the Age column is greater than 30 (works only if the column exists).

✔ 5. Group & Aggregate Data

Example: calculates average salary for each department (if columns exist).

✔ 6. Visualizations

Bar chart (average salary by department)

Line chart (trend of numeric columns)

📂 Requirements

Install required libraries:

pip install pandas matplotlib

▶️ How to Run

Place your CSV file in the project folder.

Update the filename in the script:

df = pd.read_csv("yourfile.csv")


Run the script:

python analysis.py

🧠 Code Overview
import pandas as pd
import matplotlib.pyplot as plt

# 1. Load CSV File
df = pd.read_csv("yourfile.csv")
print("First 5 rows:")
print(df.head())

# 2. Basic Info
print("\nSummary Info:")
print(df.info())
print("\nStatistical Summary:")
print(df.describe())

# 3. Missing Values
print("\nMissing values:")
print(df.isna().sum())
df.fillna(df.mean(numeric_only=True), inplace=True)

# 4. Data Filtering
if "Age" in df.columns:
    filtered = df[df["Age"] > 30]
    print("\nFiltered Rows (Age > 30):")
    print(filtered)

# 5. Grouping & Aggregation
if "Department" in df.columns and "Salary" in df.columns:
    group_data = df.groupby("Department")["Salary"].mean()
    print("\nAverage Salary by Department:")
    print(group_data)

# 6. Visualization
if "Department" in df.columns and "Salary" in df.columns:
    df.groupby("Department")["Salary"].mean().plot(kind="bar")
    plt.title("Average Salary by Department")
    plt.xlabel("Department")
    plt.ylabel("Average Salary")
    plt.show()

numeric_cols = df.select_dtypes(include="number").columns
if len(numeric_cols) > 0:
    df[numeric_cols].plot()
    plt.title("Numeric Columns Trend")
    plt.xlabel("Index")
    plt.ylabel("Values")
    plt.show()
