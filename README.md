# 📉 Telco Customer Churn Prediction

Predicting which telecom customers are likely to cancel their service, so a retention team can contact them before they leave.

## Problem
The customer success team at a telecom company wants to reduce churn. This model predicts each customer's **probability of churning**, so the team can rank customers by risk and offer retention discounts to those most likely to leave.

The two possible errors have very different costs: flagging a customer who would have stayed wastes a one-time discount, but missing a customer who actually churns loses all of their future revenue. We therefore prioritise **recall** (catching churners) while keeping **precision** reasonable.

## Data
[IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 customers, 19 features (demographics, services, contract and billing), and a churn label. 26.5% of customers churned.
See [`data/README.md`](data/README.md) for how to download it.

## Approach
1. **Data cleaning:** found 11 hidden blank values in `TotalCharges` (stored as spaces, not NaN). All were brand-new customers (tenure = 0), so they were filled with 0, the true value.
2. **Train/test split first:** 80/20 stratified split *before* exploring, to avoid data leakage. The test set was used only once, at the very end.
3. **EDA** on the training set only (see [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb)).
4. **Modelling** (see [`notebooks/02_baseline.ipynb`](notebooks/02_baseline.ipynb)):
   - 5-fold stratified cross-validation.
   - Baseline: a dummy model that always predicts "no churn", to set the floor.
   - Preprocessing pipeline: one-hot encoding for categories, scaling for numeric features, and merging duplicated categories ("No internet service" → "No").
   - **Logistic regression**, chosen for its interpretability and strong performance on tabular data.
5. **Threshold tuning:** lowered the decision threshold from 0.5 to **0.3** to catch more churners.

## Results

| Model | ROC-AUC | Recall | Precision |
|---|---|---|---|
| Baseline (always "no churn") | 0.50 | 0.00 | 0.00 |
| Logistic regression, threshold 0.5 (CV) | 0.846 | 0.54 | 0.65 |
| Logistic regression, threshold 0.3 (CV) | 0.846 | 0.77 | 0.54 |
| **Logistic regression, threshold 0.3 (final test)** | **0.842** | **0.76** | **0.52** |

The final test score closely matches cross-validation, which shows the model generalises to unseen customers. At threshold 0.3, the model **catches about 3 in 4 churners**, and about half of the customers it flags really are churners.

## Key findings
- **Contract type is the strongest signal:** month-to-month customers churn at 42.7%, vs 2.9% for two-year contracts (~15× as likely).
- **New customers are the highest risk:** churn is concentrated in the first few months of tenure.
- **Fiber optic customers churn the most** (42.1%). It is also the most expensive plan (median $92/month).
- **Electronic check payers churn at 45.7%**, vs ~15–19% for other payment methods.
- **Customers without tech support or online security** churn at ~42%, vs ~15% with them.
- **Gender has no effect** on churn (26.6% vs 26.4%).

![Churn rate by contract](reports/figures/churn_rate_Contract.png)

**Business recommendation:** focus retention efforts on new, month-to-month customers, for example by offering incentives to move to longer contracts.

## Limitations & next steps
- Only logistic regression was tuned. Tree-based models (random forest, gradient boosting) could be compared.
- The 0.3 threshold was chosen from the precision/recall trade-off. With real business numbers (customer value, discount cost, team capacity), it could be optimised directly on cost.
- `TotalCharges` overlaps heavily with `tenure × MonthlyCharges`; testing the model without it is a possible improvement.
- Next: package the model as an API (FastAPI + Docker) with tests.

## Project structure
```
├── data/               # raw & processed data (not in git; see data/README.md)
├── notebooks/
│   ├── 01_eda.ipynb        # cleaning, split, exploratory analysis
│   └── 02_baseline.ipynb   # CV, baseline, pipeline, logistic regression, threshold, final test
├── reports/figures/    # saved charts
├── requirements.txt
└── README.md
```

## Setup
Requires **Python 3.14**.

```bash
git clone https://github.com/mansi051002/telco-churn-prediction.git
cd telco-churn-prediction
python3.14 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Download the dataset as described in [`data/README.md`](data/README.md), then run `jupyter lab` and open the notebooks in order.