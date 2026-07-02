# SaaS Churn Intelligence & Retention Analytics

An end-to-end churn prediction and business intelligence project — from raw, messy customer data to a tuned XGBoost model with explainable predictions and an interactive Power BI dashboard.

## Business Problem

Subscription and e-commerce businesses lose 15-20% of their customer base annually to churn, but most companies only discover a customer was at risk *after* they've already left. This project builds a complete pipeline that identifies at-risk customers in advance, explains *why* each customer is at risk, and surfaces that information in a dashboard a non-technical manager can act on immediately.

## Key Findings

- **New customers are the #1 churn risk.** Customers in their first 3 months churn at ~40-45%, compared to under 10% for every other tenure group. Onboarding, not long-term engagement, is the biggest lever.
- **A single complaint roughly triples churn odds.** Complaint status was the second-strongest predictor across every method tested (correlation, feature importance, and SHAP).
- **Satisfaction scores are misleading in isolation.** Churn rate actually *increases* with self-reported satisfaction, peaking at score 5. Customers often rate a single interaction positively while already planning to leave for unrelated reasons (price, a competitor offer) — a reminder to interrogate surprising results rather than assume the obvious story.
- **Single customers churn 2x more than others** (26.7% vs. 12.1%) — a demographic signal worth targeted retention campaigns.
- **Engagement metrics (app hours, order count, coupon usage) were not meaningful churn predictors** in this dataset, despite being intuitive candidates — an honest negative result worth reporting rather than forcing a narrative.

## Model Performance

| Model | ROC-AUC | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression (baseline) | 0.888 | 0.734 | 0.553 | 0.631 |
| XGBoost + SMOTE (tuned) | **0.983** | **0.949** | **0.893** | **0.920** |

The tuned model catches **89% of actual churners** in the test set, compared to 55% for the baseline — a meaningful gain for any retention team acting on these predictions.

## A Data Leakage Story (and why catching it matters)

An earlier version of this pipeline returned a suspicious 0.999 ROC-AUC. Rather than reporting an unrealistic number, I investigated and found two separate leakage sources:
1. Missing values had been imputed using the target variable itself (grouping by `Churn` before filling), which let the model indirectly see the answer.
2. The raw dataset contained ~550 duplicate customer profiles under different IDs, some of which landed in both the training and test sets, letting the model "memorize" answers.

Both were fixed at the source (notebooks 02 and 05), and the corrected, honest model performance (0.983 ROC-AUC) is what's reported above. This process — and the skepticism that caught it — is documented in full in `notebooks/05_xgboost_tuning.ipynb`.

## Tech Stack

- **Python**: pandas, NumPy, scikit-learn, XGBoost, imbalanced-learn (SMOTE), Optuna, SHAP
- **Visualization**: Matplotlib, Seaborn, Power BI
- **Environment**: Jupyter Notebook

## Project Structure

```
saas-churn-intelligence/
├── data/
│   ├── raw/                  # Original dataset
│   ├── processed/            # Cleaned + feature-engineered data
│   └── exports/              # Model predictions for Power BI
├── notebooks/
│   ├── 01_data_profiling.ipynb
│   ├── 02_cleaning_engineering.ipynb
│   ├── 03_eda_cohort_analysis.ipynb
│   ├── 04_model_baseline.ipynb
│   ├── 05_xgboost_tuning.ipynb
│   └── 06_shap_explainability.ipynb
├── models/                   # Saved trained model (.pkl)
├── powerbi/
│   └── churn_dashboard.pbix
├── reports/
│   └── figures/              # Saved chart images
└── README.md
```

## Dashboard

A 3-page interactive Power BI dashboard built on the model's predictions:

1. **Executive Overview** — churn rate, total customers, at-risk count, and cashback value at risk, plus the tenure and complaint churn-rate charts.
2. **Customer Risk Matrix** — a scatter plot of every customer by tenure vs. predicted churn probability, plus a sortable, filterable action list of the top ~158 at-risk customers with the key attributes driving their risk.
3. **Cohort Analysis** — churn rate by satisfaction score and marital status, surfacing the counterintuitive and demographic findings above.

![Executive Overview](reports/figures/executive_overview.png)
![Customer Risk Matrix](reports/figures/customer_risk_matrix.png)
![Cohort Analysis](reports/figures/cohort_analysis.png)

## How to Run

```bash
# Clone the repo
git clone https://github.com/priyansh-0304/saas-churn-intelligence.git
cd saas-churn-intelligence

# Set up environment
python3 -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install jupyter notebook pandas numpy matplotlib seaborn scikit-learn xgboost shap optuna imbalanced-learn openpyxl

# Launch notebooks
jupyter notebook
```

Run notebooks 01 through 06 in order. The Power BI dashboard (`powerbi/churn_dashboard.pbix`) requires Power BI Desktop (Windows only) to open and edit.

## Author

**Priyansh Arora** — [LinkedIn](https://www.linkedin.com/in/priyansh-arora1703/) · [GitHub](https://github.com/priyansh-0304) · arorapriyansh0304@gmail.com
