# Customer Churn Prediction

A machine learning project for predicting customer churn and ranking customers by their probability of leaving a company.

The project compares three classification models:

- Logistic Regression
- Random Forest
- Gradient Boosting

The final model generates churn probabilities that can be used to prioritize customer retention efforts.

## Project Overview

Customer churn is an important business problem because identifying customers who are likely to leave allows companies to take preventive retention actions.

This project follows a complete machine learning workflow:

1. Exploratory Data Analysis
2. Data preprocessing
3. Feature engineering and encoding
4. Train/test split
5. Logistic Regression baseline
6. Random Forest
7. Gradient Boosting
8. Model comparison
9. Selection of the best model
10. Customer churn-risk prediction

## Dataset

The project uses the **Churn Modelling** customer dataset.

The target variable is:

- `Exited = 1` → Customer churned
- `Exited = 0` → Customer remained

The dataset contains customer information such as:

- Credit score
- Geography
- Gender
- Age
- Tenure
- Account balance
- Number of products
- Credit card ownership
- Active membership
- Estimated salary

Identifier columns such as `RowNumber`, `CustomerId`, and `Surname` are removed before model training.

### Dataset Setup

Download the dataset and place the CSV file inside:

```text
data/
└── Churn_Modelling.csv
```

The notebooks automatically look for a CSV file inside the `data/` directory.

## Project Structure

```text
customer-churn-prediction/
│
├── data/
│   └── Churn_Modelling.csv
│
├── artifacts/
│   ├── preprocessing.pkl
│   ├── logistic_model.pkl
│   ├── random_forest_model.pkl
│   ├── gradient_boosting_model.pkl
│   ├── best_churn_model.pkl
│   └── customer_churn_risk.csv
│
├── 01_eda.ipynb
├── 02_preprocessing.ipynb
├── 03_logistic_regression.ipynb
├── 04_random_forest.ipynb
├── 05_gradient_boosting.ipynb
├── 06_model_comparison_and_prediction.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Models

### 1. Logistic Regression

Used as an interpretable baseline model for binary classification.

### 2. Random Forest

A nonlinear ensemble model that can capture more complex relationships between customer features and churn.

### 3. Gradient Boosting

A boosting-based ensemble model used to improve predictive performance and rank customers according to churn probability.

## Model Performance

The models were evaluated using Accuracy, Precision, Recall, F1-score, and ROC-AUC.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7135 | 0.3872 | 0.7002 | 0.4987 | 0.7772 |
| Random Forest | 0.8590 | 0.7660 | 0.4423 | 0.5607 | 0.8532 |
| Gradient Boosting | **0.8705** | **0.7937** | **0.4914** | **0.6070** | **0.8697** |

### Best Model

**Gradient Boosting** achieved the highest ROC-AUC:

```text
ROC-AUC: 0.8697
```

It was selected as the final model.

## Prediction Output

The final notebook generates:

```text
artifacts/customer_churn_risk.csv
```

This file contains customer churn-risk predictions and allows customers to be ranked according to their predicted probability of churn.

This ranking can be used to identify high-risk customers for targeted retention campaigns.

## Installation

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd customer-churn-prediction
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Linux/macOS:

```bash
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Start Jupyter:

```bash
jupyter notebook
```

Run the notebooks in this order:

```text
01_eda.ipynb
        ↓
02_preprocessing.ipynb
        ↓
03_logistic_regression.ipynb
        ↓
04_random_forest.ipynb
        ↓
05_gradient_boosting.ipynb
        ↓
06_model_comparison_and_prediction.ipynb
```

The notebooks save trained models and prediction outputs inside the `artifacts/` directory.

## Key Takeaways

- Logistic Regression provides a useful interpretable baseline.
- Tree-based ensemble models significantly improve predictive performance.
- Gradient Boosting achieved the highest ROC-AUC of **0.8697**.
- Churn probability can be used to rank customers according to retention risk.
- The project demonstrates a complete end-to-end supervised machine learning workflow.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook
