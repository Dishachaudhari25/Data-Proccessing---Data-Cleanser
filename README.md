# Data Cleanser | Data Cleaning & Preprocessing Using Python

## 📌 Project Overview

The Data Cleanser project focuses on data preprocessing and feature engineering using a healthcare dataset. The main objective is to improve data quality by handling missing values, detecting outliers, and preparing a clean dataset for further analysis.

This project uses Python libraries and different data cleaning techniques to make the dataset more consistent and reliable.

## 🎯 Project Objectives

- Identify and analyze missing values.
- Apply different missing value imputation techniques.
- Detect outliers in numerical columns.
- Apply outlier treatment methods.
- Compare data before and after cleaning.
- Generate and save the final cleaned dataset.

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📂 Dataset Information

The project uses a Healthcare / Patient Health Records dataset.

Important attributes include:

- Age
- BMI
- Blood Pressure
- Cholesterol
- Glucose
- Gender
- Region

## 🔍 Project Workflow

### Part A: Handling Missing Values

Different techniques are used to handle missing values:

1. **Simple Imputer:** Uses median and most frequent strategies.
2. **Most Frequent Imputation:** Fills missing categorical values.
3. **Missing Indicator:** Creates additional columns to identify originally missing values.
4. **Random Sample Imputation:** Replaces missing values using randomly selected observed values.
5. **KNN Imputer:** Estimates missing numerical values using nearby data points.
6. **MICE Algorithm:** Introduced for iterative imputation.

### Part B: Handling Outliers

Different outlier detection and treatment techniques are applied:

1. **Z-Score Method:** Identifies outliers using standard deviation.
2. **IQR Method:** Detects outliers using quartiles.
3. **Percentile Method:** Identifies extreme values using percentile limits.
4. **Winsorization Method:** Handles extreme values by limiting them to specified boundaries.

### Part C: Final Cleaned Dataset

- Created the final cleaned dataset.
- Compared missing values before and after cleaning.
- Checked total rows and columns.
- Checked duplicate records.
- Generated descriptive statistical summaries.
- Exported the cleaned dataset into a CSV file.

## 📊 Visualizations

The project includes:

- Missing Values Percentage Chart
- Outlier Detection Boxplot
- Before and After Outlier Treatment Comparison

## 📁 Project Files

| File Name | Description |
|---|---|
| `Data Cleanser.ipynb` | Main Python Jupyter Notebook |
| `missing_value_summary.csv` | Missing values summary report |
| `final_cleaned_dataset.csv` | Final cleaned healthcare dataset |

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the Jupyter Notebook.
4. Make sure the healthcare dataset is available at the correct file path.
5. Run all notebook cells step by step.
6. Check the generated CSV files and visualizations.

## 📌 Final Conclusion

This project demonstrates the importance of data cleaning and preprocessing in data analysis. Different imputation techniques were applied to handle missing values, while multiple statistical methods were used to detect and treat outliers.

The before-and-after comparison helps evaluate improvements in data quality. Finally, the cleaned dataset was exported into a CSV file, making it ready for further data analysis and machine learning applications.

## 👩‍💻 Author

**Disha Chaudhari**

Data Cleaning | Python | Data Analysis | Data Preprocessing
