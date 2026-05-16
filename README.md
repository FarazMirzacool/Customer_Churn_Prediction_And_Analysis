
# Telco Customer Churn - Exploratory Data Analysis (EDA)

This repository contains a comprehensive Exploratory Data Analysis (EDA) and data visualization notebook focused on predicting and understanding customer churn using the popular **IBM Telco Customer Churn dataset**. 

Customer churn occurs when customers stop doing business with a company. Analyzing churn helps businesses identify patterns, improve customer retention strategies, and maximize customer lifetime value.

## 📌 Project Overview

The objective of this notebook is to clean, process, and analyze the dataset to find key factors that influence customer churn. The analysis ranges from basic data sanity checks to advanced static and interactive visualizations.

## 📊 Dataset Description

The dataset used is the **Telco Customer Churn dataset** (`WA_Fn-UseC_-Telco-Customer-Churn.csv`), which contains information about $7,043$ customers and $21$ features.

Key features analyzed include:
- **Demographics:** Senior citizens, partners, and dependents.
- **Customer Account Info:** Tenure (months the customer has stayed), contract type, payment method, paperless billing, monthly charges, and total charges.
- **Services Signed Up For:** Internet service type (DSL, Fiber optic, None).
- **Target Variable:** `Churn` (Whether the customer left within the last month — Yes or No).

## 🛠️ Key Pipeline & Features

### 1. Data Inspection & Profiling
- Initial analysis of data shape, structure, and column data types using `.head()`, `.info()`, and `.describe()`.
- Investigating unique values for key categorical columns like `PaymentMethod`.

### 2. Data Cleaning & Preprocessing
- **Feature Dropping:** Dropped the `gender` column as part of simplifying feature selection.
- **Type Conversion:** Converted `TotalCharges` from an object/string type to numeric.
- **Missing Value Treatment:** Identified and handled missing/null entries in `TotalCharges` by replacing them with $0$.
- **Sorting:** Sorted data systematically by customer `tenure` to analyze loyalty progressions.

### 3. Exploratory Data Analysis & Visualizations
The notebook includes detailed visualizations categorized into:
- **Target Distribution:** A count plot evaluating the class balance/imbalance of `Churn`.
- **Continuous Features vs. Churn:** Kernel Density Estimate (KDE) plots illustrating how `tenure`, `MonthlyCharges`, and `TotalCharges` behave for churned vs. retained customers.
- **Categorical Analysis:** Subplot grids analyzing the correlation between Churn and features like `Contract` types, `PaymentMethod`, `InternetService`, and `PaperlessBilling`.
- **Demographic Churn Ratios:** Stacked bar charts showing the proportion of churn across `SeniorCitizen`, `Partner`, and `Dependents` groups.
- **Interactive Visualization:** An interactive histogram built with **Plotly Express** mapping `tenure` against `Churn` alongside marginal box plots for distribution insights.

## 🚀 Dependencies & Installation

To run this notebook locally, ensure you have Python installed along with the following packages:

```bash
pip install pandas numpy matplotlib seaborn plotly


<img width="909" height="270" alt="image" src="https://github.com/user-attachments/assets/8a65fd2d-cdf3-40cb-9245-4f5a489de26a" />

<img width="927" height="279" alt="image" src="https://github.com/user-attachments/assets/98523a75-73cc-4bd8-a5d0-bf403d81051e" />


📈 Key Insights Derived (Summary)
Tenure: Customers with shorter tenure have a significantly higher likelihood of churning.

Contracts: Month-to-month contracts exhibit much higher churn rates compared to one-year or two-year commitments.

Charges: Higher monthly charges correlate with a higher probability of customer defection.

🔮 Future Roadmap
Implement feature engineering (one-hot encoding for categorical variables).

Handle class imbalance using techniques like SMOTE.

Train predictive Machine Learning classification models (e.g., Logistic Regression, Random Forest, XGBoost) to classify potential churners.

Evaluate models using Precision, Recall, and AUC-ROC scores.

📄 License
This project is open-source and available under the MIT License.


***

### 💡 Tips for adding this to your GitHub:
1. Create a new file in your GitHub repository named `README.md`.
2. Copy the block above and paste it directly into that file.
3. Replace `YOUR_USERNAME` and `YOUR_REPOSITORY_NAME` under the **How to Run** sectio

