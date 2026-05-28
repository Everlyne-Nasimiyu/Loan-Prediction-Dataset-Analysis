# Loan Prediction Dataset Analysis

## Project Overview
This project involves the initial exploration and statistical analysis of a Loan Prediction dataset. The goal is to understand the distribution of various features, particularly focusing on loan amounts, to identify potential patterns or anomalies that could influence loan approval decisions.

## Dataset
The dataset used in this project is `Loan_prediction_dataset.csv`. It contains information related to loan applicants, including:
-   `Loan_ID`: Unique loan identification.
-   `Gender`: Male/Female.
-   `Married`: Applicant married (Yes/No).
-   `Dependents`: Number of dependents.
-   `Education`: Applicant Education (Graduate/Not Graduate).
-   `Self_Employed`: Self-employed (Yes/No).
-   `ApplicantIncome`: Applicant income.
-   `CoapplicantIncome`: Coapplicant income.
-   `LoanAmount`: Loan amount in thousands.
-   `Loan_Amount_Term`: Term of loan in months.
-   `Credit_History`: Credit history meets guidelines.
-   `Property_Area`: Urban/Semiurban/Rural.
-   `Loan_Status`: Loan approved (Y/N).

## Analysis Performed

### 1. Data Loading and Initial Inspection
The dataset was loaded into a pandas DataFrame. Initial rows were displayed to confirm successful loading and to get a first glance at the data structure and content.

### 2. Basic Statistical Analysis of Loan Amounts
The `LoanAmount` column was converted to a numeric type, handling any non-numeric entries by coercing them to `NaN` (Not a Number). Basic descriptive statistics, including mean, median, and standard deviation, were calculated for the `LoanAmount` to understand its central tendency and dispersion.

## Technologies Used
-   Python
-   pandas
-   NumPy

## How to Run
1.  Ensure you have Python installed.
2.  Install the required libraries: `pip install pandas numpy`.
3.  Download the `Loan_prediction_dataset.csv` file and place it in the same directory as the notebook or update the file path in the notebook.
4.  Run the Jupyter/Colab notebook cells sequentially.
