# CreditWise Loan System

## Machine Learning-Based Loan Approval Prediction

### 1. Project Overview

CreditWise Loan System is a Machine Learning project designed to automate the initial loan approval assessment process.

Financial institutions often rely on manual verification of loan applications, which can be time-consuming and inconsistent. This project aims to develop an intelligent system that analyses applicant information and predicts whether a loan application should be **Approved or Rejected**.

The system uses historical loan application data to identify patterns and support faster, more consistent lending decisions. Final decisions should remain subject to human verification.

### 2. Problem Statement

A financial institution faces two major challenges:

- Good customers may get rejected, resulting in lost business opportunities.
- High-risk customers may get approved, potentially causing financial losses.

CreditWise aims to address these challenges through a Machine Learning-based loan approval prediction system.

### 3. Dataset Description

Each row represents an individual loan applicant.

The dataset contains the following attributes:

| Feature | Description |
|---|---|
| Applicant_ID | Unique applicant identifier |
| Applicant_Income | Monthly applicant income |
| Coapplicant_Income | Monthly co-applicant income |
| Employment_Status | Employment category |
| Age | Applicant age |
| Marital_Status | Marital status |
| Dependents | Number of dependents |
| Credit_Score | Credit bureau score |
| Existing_Loans | Number of existing loans |
| DTI_Ratio | Debt-to-Income ratio |
| Savings | Applicant savings balance |
| Collateral_Value | Value of collateral |
| Loan_Amount | Requested loan amount |
| Loan_Term | Loan duration in months |
| Loan_Purpose | Purpose of the loan |
| Property_Area | Urban, Semi-Urban, or Rural |
| Education_Level | Applicant education level |
| Gender | Applicant gender |
| Employer_Category | Employer classification |
| Loan_Approved | Target variable (1 = Approved, 0 = Rejected) |

### 4. Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### 5. Project Workflow

1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Data preprocessing and cleaning
4. Feature engineering and encoding
5. Model training
6. Model evaluation
7. Hyperparameter tuning
8. Loan approval prediction

### 6. Project Structure

```text
Loan-Approval-Prediction/
│
├── data/
│   └── loan.csv
│
├── main.ipynb
├── requirements.txt
└── README.md
```

### 7. Installation and Usage

Clone the repository:

```bash
git clone https://github.com/Ad1tyaBhalerao/Minor-Projects.git
```

Navigate to the project directory:

```bash
cd Minor-Projects/Loan-Approval-Prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook main.ipynb
```

### 8. Future Improvements

- Develop a web-based loan prediction interface.
- Integrate real-time applicant data.
- Improve model explainability.
- Evaluate fairness across applicant groups.
- Deploy the trained model through an API.

### 9. Disclaimer

This project is developed for educational and machine learning practice purposes. Predictions should not be treated as final financial decisions.
