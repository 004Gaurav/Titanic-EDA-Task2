# Titanic EDA Final Report

## Project Overview
This report summarizes exploratory data analysis (EDA) performed on the Titanic training dataset. The goal was to understand data structure, missingness, distributions, and key factors associated with survival.

## Dataset Summary
- **Rows:** 891
- **Columns:** 12
- **Target:** `Survived` (binary)
- **Data types:** 5 numeric (int), 2 numeric (float), 5 categorical (object)

## Missing Values
- **Cabin:** 687 missing (~77%)
- **Age:** 177 missing (~20%)
- **Embarked:** 2 missing
- Other columns have no missing values.

## Data Cleaning
- **Age:** Imputed with median (robust to outliers).
- **Cabin:** Dropped due to heavy missingness.
- **Embarked:** Imputed with mode.

## Outlier Handling
- Outliers detected using IQR for `Fare`, `Age`, `SibSp`, `Parch`.
- **Fare** and **Age** were capped (winsorized at 5th–95th percentile).
- **Fare** was log-transformed to reduce right-skew.
- **SibSp** and **Parch** outliers retained because they represent meaningful family sizes.

## Key EDA Findings
- **Survival by Sex:**
  - Female survival rate is much higher than male (about 74% vs 19%).
- **Survival by Passenger Class:**
  - Higher classes show better survival; Class 1 > Class 2 > Class 3.
- **Survival by Age Group:**
  - Children show the highest survival rate. Seniors are lowest (few records in this bin).

## Visual Insights
- Boxplots show strong skew in **Fare**, motivating log transformation.
- Histogram of **Age** shows most passengers are young adults (~20–30), with a small elderly tail.

## Conclusion
The data shows strong relationships between survival and **sex**, **class**, and **age group**. Missingness was handled with median/mode imputation and dropping the highly sparse `Cabin` column. Outlier treatment and log transformation improved distributional stability for modeling.
