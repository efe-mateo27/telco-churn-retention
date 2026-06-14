# Telco Customer Churn — Churn Risk Scoring & Business Insights

This project analyzes customer churn for a subscription-style telco business and delivers:
- actionable churn insights through exploratory data analysis
- churn hotspot analysis across customer segments
- a churn risk model using Logistic Regression and Gradient Boosting
- Top-K targeting evaluation for retention campaigns
- explainability outputs and a high-risk customer export

---

## Business goal
Reduce churn by identifying high-risk customers early, understanding the strongest churn drivers, and evaluating targeting strategies under real constraints, such as only being able to contact the top K% highest-risk customers.

---

## Dataset
Dataset: Telco Customer Churn

Local dataset file:
`WA_Fn-UseC_-Telco-Customer-Churn.csv`

Dataset summary:
- **Rows:** 7,043 customers
- **Columns:** 21 original features
- **Target:** `Churn` (Yes/No), modeled as `ChurnFlag` (1/0)
- **Overall churn rate:** **26.54%**

---

## Data cleaning
A known dataset issue was handled in the notebook:
- `TotalCharges` was stored as text and contained **11 blank values**
- Cleaning approach:
  - stripped whitespace
  - converted `TotalCharges` to numeric
  - imputed blank values:
    - if `tenure == 0`, then `TotalCharges = 0`
    - otherwise, `TotalCharges ≈ MonthlyCharges × tenure`

---

## Key visuals

### Segment hotspots
![Contract vs Internet hotspot](heatmap_contract_vs_internet.png)

![Month-to-month TechSupport vs OnlineSecurity](heatmap_mtm_techsupport_vs_onlinesecurity.png)

### Model performance
![ROC Curve](roc_logreg.png)

![Precision-Recall Curve](pr_logreg.png)

---

## Key insights

### 1. Contract type is the strongest churn indicator
Churn rate by contract:
- Month-to-month: **42.71%**
- One-year: **11.27%**
- Two-year: **2.83%**

Customers on month-to-month contracts churn at a far higher rate than customers on longer contracts.

---

### 2. Payment method is strongly associated with churn
Churn rate is highest among customers using:
- Electronic check: **45.29%**

This suggests that customers using electronic checks may be a high-risk segment for retention targeting.

---

### 3. Fiber optic customers are a major churn hotspot
Churn rate by internet service:
- Fiber optic: **41.89%**
- DSL: **18.96%**
- No internet service: **7.40%**

Fiber optic customers appear to be a key risk group, especially when combined with month-to-month contracts.

---

### 4. The highest-risk segment is Month-to-month + Fiber optic
The biggest churn hotspot found in the heatmap was:
- **Month-to-month + Fiber optic = 54.6% churn (n=2128)**

Within month-to-month customers, churn was also highest when:
- **TechSupport = No AND OnlineSecurity = No → 54.7% churn (n=2165)**

---

## Modeling
Two models were trained and compared:

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | **0.8421** | 0.6343 |
| HistGradientBoosting | 0.8338 | **0.6418** |

Logistic Regression was selected as the main model because it had the strongest ROC-AUC and provided clear coefficient-based explainability.

---

## Top-K targeting
Instead of using only a fixed 0.5 threshold, this project evaluates a realistic retention campaign question:

> If we only target the top K% highest-risk customers, how many churners do we capture?

Logistic Regression Top-K results:

| Top K% targeted | Threshold | Precision | Recall |
|---:|---:|---:|---:|
| 5%  | 0.7189 | 0.7746 | 0.1471 |
| 10% | 0.6606 | 0.7447 | 0.2807 |
| 15% | 0.5983 | 0.7170 | 0.4064 |
| 20% | 0.5271 | 0.6596 | 0.4973 |
| 25% | 0.4756 | 0.6289 | 0.5936 |

Interpretation:
- **Top 10%** is highly efficient, with strong precision.
- **Top 20%** captures roughly half of churners with acceptable precision.

---

## Explainability
Using Logistic Regression coefficients, the strongest churn risk increasers were:
- `InternetService_Fiber optic`
- `Contract_Month-to-month`
- `PaymentMethod_Electronic check`
- `OnlineSecurity_No`
- `TechSupport_No`

The strongest churn risk reducers were:
- `tenure`
- `Contract_Two year`
- `InternetService_DSL`

Note: `tenure`, `MonthlyCharges`, and `TotalCharges` are correlated, so price-related coefficients should be interpreted carefully. Business interpretation prioritizes stable categorical drivers such as contract type, payment method, internet service, tech support, and online security.

---

## Impact estimate
Using Top-20% targeting with a conservative **10% save rate** among expected churners:

From `impact_estimate_top20.csv`:
- **Top K:** 20%
- **Threshold:** 0.5352
- **Targeted customers:** 1,409
- **Expected churners in target:** 933.25
- **Expected saved customers:** 93.32
- **Expected monthly revenue saved:** 7,624.15

This is an approximate business impact estimate using:

`MonthlyCharges × churn_probability × save_rate`

---

## Key files included
- `Project1.ipynb`
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- `requirements.txt`
- `baseline_logreg_metrics.csv`
- `hgb_metrics.csv`
- `logreg_topk_thresholds.csv`
- `hgb_topk_thresholds.csv`
- `logreg_coefficients_full.csv`
- `logreg_top_positive_drivers.csv`
- `logreg_top_negative_drivers.csv`
- `top_50_high_risk_customers_logreg.csv`
- `impact_estimate_top20.csv`
- `heatmap_contract_vs_internet.png`
- `heatmap_mtm_techsupport_vs_onlinesecurity.png`
- `roc_logreg.png`
- `pr_logreg.png`

---

## How to run
1) Install dependencies:

```bash
pip install -r requirements.txt

2. Run the notebook:

* Telco_Churn_Retention.ipynb