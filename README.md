# Big Data Analytics – Task 02

## Overview

This repository contains **Task 02** of my **Big Data Analytics (BDA)** coursework.

The task focuses on performing **data analysis and visualization** using Python on the **Sample Superstore dataset**. Various visualization techniques are used to understand sales, profit, discounts, data distribution, and relationships between numerical variables.

---

## Objectives

The main objectives of this task are:

* To explore and understand the dataset
* To perform basic data preprocessing
* To analyze sales and profit across different categories
* To visualize data using different plots
* To study the relationship between discount and profit
* To identify correlations between numerical variables

---

## Technologies & Libraries Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical data visualization
* **Google Colab / Jupyter Notebook**

---

## Dataset

The project uses the **Sample Superstore dataset**.

The dataset contains information related to:

* Orders
* Sales
* Profit
* Discount
* Categories
* Order Date
* Ship Date
* and other numerical and categorical attributes

The dataset is loaded using Pandas:

```python
df = pd.read_csv("samplesuperstore - samplesuperstore.csv")
```

---

## Data Preprocessing

The following preprocessing steps were performed:

### 1. Data Exploration

Basic dataset information was examined using:

```python
df.head()
df.info()
df.describe()
```

### 2. Date Conversion

The `Order Date` and `Ship Date` columns were converted into datetime format.

```python
df['Order Date'] = pd.to_datetime(df['Order Date'])
df['Ship Date'] = pd.to_datetime(df['Ship Date'])
```

### 3. Delivery Days

A new column named **Delivery Days** was created to calculate the number of days between order and shipping.

```python
df['Delivery Days'] = (df['Ship Date'] - df['Order Date']).dt.days
```

### 4. Missing Value Check

Missing values were checked using:

```python
df.isnull().sum()
```

---

# Data Visualization & Analysis

## 1. Bar Plots

Bar plots were created to compare **sales and profit across categories**.

### Visualizations:

* Profit by Category
* Sales Distribution by Category

These plots help compare the performance of different product categories.

The analysis specifically considers the question:

> Which category generates maximum profit?

---

## 2. Box Plots

Box plots were used to understand:

* Data distribution
* Median
* Outliers
* Variation

### Visualizations:

* Overall Profit Distribution
* Profit Variation Across Categories

These visualizations help understand how profit varies between different categories.

---

## 3. Discount vs Profit Analysis

A scatter plot was created to analyze the relationship between **Discount** and **Profit**.

```python
sns.scatterplot(
    data=df,
    x="Discount",
    y="Profit"
)
```

### Purpose

The analysis focuses on understanding whether higher discounts are associated with changes in profitability.

### Question

> At what discount level does profit start decreasing?

---

## 4. Correlation Heatmap

A correlation heatmap was created to understand the relationships between numerical variables.

First, numerical columns were selected:

```python
numeric_df = df.select_dtypes(include="number")
```

Then correlation values were calculated:

```python
corr = numeric_df.corr()
```

Finally, a heatmap was generated using Seaborn.

```python
sns.heatmap(corr, annot=True)
```

### Purpose

Correlation helps identify the strength and direction of relationships between numerical variables.

---

## Visualizations Included

The project includes the following visualizations:

| Visualization          | Purpose                                              |
| ---------------------- | ---------------------------------------------------- |
|    Bar Plot            | Compare sales and profit across categories           |
|    Box Plot            | Analyze profit distribution and variation            |
|    Scatter Plot        | Analyze discount vs profit                           |
|    Correlation Heatmap | Understand relationships between numerical variables |
|    Histogram           | View sales distribution                              |

---

## Key Learning Outcomes

Through this task, I learned how to:

* Load and explore a dataset using Pandas
* Perform basic data preprocessing
* Convert date columns into datetime format
* Create new calculated columns
* Group data for analysis
* Create different types of visualizations
* Analyze distributions and outliers
* Study relationships between variables
* Calculate and visualize correlations

---

## Project Structure

```text
BDA-Task-02/
│
├── BDA_Task_02.ipynb
├── bda_task_02.py
├── samplesuperstore - samplesuperstore.csv
└── README.md
```

---

## How to Run

### Using Google Colab

1. Open `BDA_Task_02.ipynb`
2. Upload the Sample Superstore dataset
3. Run the cells sequentially
4. View the generated visualizations

### Using Jupyter Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

Then open:

```bash
jupyter notebook BDA_Task_02.ipynb
```

---
