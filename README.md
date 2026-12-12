# Titanic Dataset – Data Cleaning and Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python. The aim is to handle missing values, encode categorical data, visualize the age distribution, and export the cleaned dataset.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset
The Titanic dataset contains passenger information such as age, gender, passenger class, fare, and survival status.

## Data Cleaning Steps
1. Loaded the Titanic dataset using Pandas.
2. Checked the dataset structure and statistical information.
3. Identified missing values.
4. Filled missing Age values using the median.
5. Filled missing Embarked values using the mode.
6. Removed the Cabin column because it contained many missing values.
7. Applied Label Encoding to the Sex column.
8. Applied One-Hot Encoding to the Embarked column.
9. Visualized the age distribution using a histogram.
10. Exported the cleaned dataset as a CSV file.

## Project Files
- `Titanic-Dataset.csv` – Original dataset.
- `Titanic_Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process.
- `Titanic_Cleaned.csv` – Final cleaned dataset.

## Final Dataset
- Total rows: 891
- Total columns: 13
- Missing values: 0

## Conclusion
The Titanic dataset was successfully cleaned and preprocessed. Missing values were handled, categorical columns were encoded, and the final cleaned dataset was exported for further analysis and machine learning.
