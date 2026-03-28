# Titanic EDA - Task 2

This repository contains an exploratory data analysis (EDA) of the Titanic training dataset for the Data Analysis with Python Internship Task 2.

## Project Structure
- `dataset/` - Input data files (e.g., `train.csv`)
- `notebook/` - Jupyter notebook with the analysis (`Titanic_Analysis.ipynb`)
- `Final_Report.md` - Concise written summary of findings

## Key Steps Performed
- Data overview (`info`, `describe`, `dtypes`, `nunique`)
- Missing value analysis and handling
- Outlier detection and treatment (winsorizing + log transform for `Fare`)
- Survival analysis by sex, class, and age group
- Visualizations (boxplots, bar charts, histogram)

## How to Run
1. Create/activate a Python environment (3.8+ recommended).
2. Install dependencies:

```bash
pip install pandas numpy seaborn matplotlib scipy
```

3. Open the notebook:

```bash
jupyter notebook notebook/Titanic_Analysis.ipynb
```

## Dataset
The analysis uses the Kaggle Titanic dataset (`train.csv`) placed in the `dataset/` folder.
Source: https://www.kaggle.com/competitions/titanic/data?utm_source=chatgpt.com&select=train.csv

## Outputs
- `Final_Report.md` summarizes the EDA findings.

## Notes
If you open the notebook in a different working directory, update the dataset path accordingly, for example:

```python
df = pd.read_csv(r"E:\Maincrafts Technology Internship Program\TASK_2\dataset\train.csv")
```
