# Task 5 – Exploratory Data Analysis (EDA)

## Project Overview
This project was completed as part of the Elevate Labs Data Analyst Internship. The objective was to perform Exploratory Data Analysis (EDA) on the Titanic dataset to identify patterns, trends, relationships and anomalies.

The analysis was performed using Python in Google Colab with Pandas, NumPy, Matplotlib and Seaborn.

## Objectives
- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Perform statistical analysis.
- Explore relationships between variables.
- Identify patterns, trends and potential outliers.
- Visualize findings using different charts.
- Summarize meaningful insights.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The Titanic dataset from Kaggle was used.

Files:
- `train.csv` – Main dataset containing passenger information and survival status.
- `test.csv` – Additional passenger records.
- `gender_submission.csv` – Sample survival predictions.

The primary analysis was performed using `train.csv`, which contains 891 records and 12 columns.

## Analysis Performed

### 1. Data Exploration
- Displayed the first five records.
- Examined dataset dimensions and information.
- Used `describe()` for statistical summaries.
- Checked missing values and duplicate records.
- Used `value_counts()` to examine categorical variables.

### 2. Data Cleaning
- Created a separate working dataset.
- Replaced missing Age values using the median.
- Replaced missing Embarked values using the mode.
- Removed Cabin due to a high number of missing values.
- Created additional features such as FamilySize, IsAlone and AgeGroup.

### 3. Univariate Analysis
- Survival distribution.
- Gender distribution.
- Age distribution.
- Passenger class distribution.
- Fare distribution.

### 4. Bivariate Analysis
- Survival by gender.
- Survival by passenger class.
- Age versus fare.
- Survival by embarkation point.

### 5. Multivariate Analysis
- Correlation heatmap.
- Pairplot.
- Survival rate by age group and gender.

### 6. Outlier and Skewness Analysis
- Age boxplot.
- Fare boxplot.
- Numerical skewness analysis.
- Fare outlier detection using the IQR method.

### 7. Statistical Findings
Calculated survival rates based on:
- Overall passenger population.
- Gender.
- Passenger class.
- Age group.
- Family size.

## Key Learning Outcomes
- Understanding the importance of Exploratory Data Analysis.
- Learning how to inspect and clean datasets.
- Using statistical methods to understand data distributions.
- Creating visualizations to identify relationships.
- Detecting missing values, skewness and potential outliers.
- Extracting meaningful insights from raw data.

## Deliverables
- `Elevate_Labs_Task_5_EDA.ipynb` – EDA notebook.
- `Elevate_Labs_Task_5_EDA_Report.pdf` – PDF report.
- `train.csv` – Primary dataset.
- `test.csv` – Additional dataset.
- `gender_submission.csv` – Sample submission file.

## Conclusion
Exploratory Data Analysis was performed on the Titanic dataset using statistical methods and visualizations. The analysis helped identify patterns and relationships between passenger characteristics and survival outcomes.

Different techniques, including histograms, boxplots, scatterplots, pairplots and correlation heatmaps, were used to understand the dataset.

This project demonstrates how EDA helps transform raw data into meaningful insights and supports better data-driven understanding.

## Repository Structure

```text
Elevate_Labs_Internship_Task_5/
│
├── Elevate_Labs_Task_5_EDA.ipynb
├── Elevate_Labs_Task_5_EDA_Report.pdf
├── train.csv
├── test.csv
├── gender_submission.csv
└── README.md
```
