# Swynex Technologies – Data Science Internship

## Task 01: Prepare Customer History

### 1. Project Overview
This project focuses on preparing a synthetic customer history dataset for a customer churn prediction task. The main objective is to inspect the dataset, identify data-quality issues, encode categorical variables, and prepare training and testing datasets.

### 2. Dataset Description
The practice dataset contains 160 customer records and 6 columns.

| Column | Description |
|---|---|
| customer_id | Synthetic customer identifier |
| tenure_months | Customer tenure in months |
| monthly_charge | Monthly charge |
| tickets | Number of customer support tickets |
| contract | Customer contract type |
| churn | Customer churn indicator |

The dataset is synthetic and intended only for educational purposes.

### 3. Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy

### 4. Data Inspection and Cleaning
The dataset was inspected using Pandas.

Results:
- Total records: 160
- Total original columns: 6
- Missing values: 0
- Duplicate rows: 0

No missing values or duplicate rows were found.

### 5. Categorical Encoding
The `contract` column contained three categories:
- Monthly
- Annual
- Quarterly

One-Hot Encoding was applied using Pandas `get_dummies()` to convert the contract categories into numerical columns:

- contract_Annual
- contract_Monthly
- contract_Quarterly

The original customer identifier was preserved as text.

### 6. Train-Test Split
The prepared dataset was divided into training and testing sets using an 80:20 split.

| Dataset | Records |
|---|---:|
| Training | 128 |
| Testing | 32 |
| Total | 160 |

The `churn` column was retained as the target variable, while `customer_id` was excluded from the model input features.

### 7. Validation and Testing
Three validation cases were performed.

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal input | PASS |
| T02 | Missing or empty input | PASS |
| T03 | Constraint violation (negative tenure) | PASS |

All three checks produced the expected results.

### 8. Project Structure

```text
Swynex_Task_01/
│
├── original_data/
│   ├── practice-data.csv
│   ├── data-dictionary.csv
│   └── validation-template.csv
│
├── working_files/
│   └── customer_history.ipynb
│
├── final_output/
│   ├── cleaned_customer_history.csv
│   ├── train_data.csv
│   └── test_data.csv
│
├── validation_evidence/
│   └── validation_results.csv
│
├── documentation/
│
└── README.md
```

### 9. How to Reproduce
1. Install Python and Jupyter Notebook.
2. Install Pandas and NumPy.
3. Open `customer_history.ipynb` in Jupyter Notebook.
4. Ensure the original CSV files are in the `original_data` folder.
5. Run the notebook cells in order.
6. Check the generated datasets in `final_output`.

### 10. Conclusion
The customer history dataset was successfully inspected and prepared. Contract categories were encoded, the dataset was divided into training and testing sets, and three validation cases were performed.

The prepared datasets are ready for use in subsequent customer churn analysis and machine learning exercises.

---

**Internship:** Swynex Technologies  
**Program:** Data Science Internship  
**Task:** 01 – Prepare Customer History  
**Data:** Synthetic practice dataset
