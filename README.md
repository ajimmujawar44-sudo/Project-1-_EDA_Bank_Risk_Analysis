# Bank Loan Default Risk Analysis

**Author:** Ajim Mujawar

## Project Overview

This project explores customer and previous-loan application data to understand patterns associated with bank loan repayment and default risk.

The analysis is performed using Python in a Jupyter Notebook. It includes data inspection, data cleaning, missing-value analysis, feature exploration, and visual analysis of customer and loan characteristics.

## Business Problem

Banks need to understand which customer and loan characteristics are associated with repayment difficulties. Exploratory Data Analysis (EDA) can help identify patterns in the available data and support better risk assessment.

## Project Objectives

- Understand the structure and quality of the datasets.
- Identify and investigate missing values.
- Explore customer and previous loan application information.
- Analyze the distribution of the target variable (`TARGET`).
- Compare customer and loan characteristics across repayment outcomes.
- Present observations that may help inform further risk analysis.

## Datasets

The notebook uses two datasets:

- **Application data:** customer application information.
- **Previous application data:** customers' previous loan application information.

The datasets are joined for additional exploratory analysis.

> Dataset files are not included in this repository. Add them locally using the folder structure and instructions you maintain for your copy of the dataset. Check the dataset's license and terms before redistributing it.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository Structure

```text
bank-loan-default-risk-analysis/
├── data/
│   └── README.md
├── notebooks/
│   └── 01_bank_loan_eda.ipynb
├── reports/
│   └── key_findings.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-github-username>/bank-loan-default-risk-analysis.git
cd bank-loan-default-risk-analysis
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the datasets

Place the required dataset files in the `data/` directory. Update the notebook's file paths to use paths relative to the project directory rather than machine-specific absolute paths.

### 5. Run the notebook

```bash
jupyter notebook
```

Open `notebooks/01_bank_loan_eda.ipynb` and run the cells.

## Main Analysis Areas

- Dataset shape, columns, and data types
- Missing-value analysis
- Data cleaning and feature preparation
- Target-class distribution
- Univariate and bivariate analysis
- Previous application analysis
- Combined customer and previous-application analysis
- Business observations from the EDA

## Important Note

This repository currently presents an **Exploratory Data Analysis (EDA) project**. It does not claim to provide a trained or validated loan-default prediction model, a production risk-scoring system, or a deployed application.

## Future Improvements

- Refactor reusable cleaning and analysis steps into Python modules.
- Add a documented feature-engineering pipeline.
- If developing a prediction model, use a leakage-safe train/test split and evaluate it with suitable classification metrics such as precision, recall, F1-score, ROC-AUC, and PR-AUC.
- Consider an optional Streamlit dashboard to present the EDA findings interactively.

## Author

**Ajim Mujawar**

- GitHub: https://github.com/ajimmujawar44
- LinkedIn: https://linkedin.com/in/ajim-mujawar-data-scientist
