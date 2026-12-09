
# SWYNEX - Data Cleaning & Preparation

## Project Overview
This project focuses on cleaning and preparing a raw dataset
using Python and Pandas.

The Titanic Passenger Dataset is used to identify and handle
missing values, duplicate records, incorrect data types,
and inconsistent values.

## Dataset Information
- Dataset: Titanic Passenger Dataset
- Original Records: 891
- Original Columns: 12
- Cleaned Columns: 11
- Format: CSV

## Technologies Used
- Python
- Pandas
- NumPy
- Google Colab

## Data Cleaning Operations

1. Identified missing values.
2. Checked duplicate records.
3. Removed duplicate records.
4. Filled missing Age values using median.
5. Filled missing Fare values using median.
6. Filled missing Embarked values using mode.
7. Removed Cabin due to excessive missing values.
8. Standardized categorical values.
9. Corrected numeric data types.
10. Exported the cleaned dataset.

## Project Structure

- data/titanic_raw.csv
- data/titanic_cleaned.csv
- notebooks/data_cleaning.ipynb
- README.md
- requirements.txt

## How to Run

Install dependencies:

pip install -r requirements.txt

Open the notebook using Google Colab or Jupyter Notebook.

## Conclusion

This project demonstrates the importance of data cleaning
and preparation before performing data analysis.

Completed as part of the SWYNEX Internship - Task 1.

## Author
Mallela Obul Reddy
