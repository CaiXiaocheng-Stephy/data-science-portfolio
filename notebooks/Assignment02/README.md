# CISC7204 Assignment 02: Customer Segmentation and Repeat-Purchase Prediction

**Authors:** Cai Xiaocheng (MC651373) and Shao Zihao (MC651762)  
**Course:** CISC7204 Data Science, University of Macau

This repository presents an executed Python notebook that uses RFM-based
K-Means clustering and time-based predictive modelling to study six-month
repeat purchasing among e-commerce customers.

## Research questions

1. What behavioural customer segments emerge from recency, frequency, and monetary measures?
2. How accurately do pre-cutoff customer features predict repeat purchase over the next six months?

## Data

This assignment reuses the [E-Commerce Sales Analytics Dataset](https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics)
from Assignment 01. Dataset publisher: Shair Khan. Licence: CC0 Public Domain.

The raw CSV files are not redistributed here. Download these four files into a
local `data/` folder:

- `ecommerce_sales_customer_analytics_150k.csv`
- `customer_master.csv`
- `order_items.csv`
- `product_catalog.csv`

## Analysis design

- **Population:** completed and paid USD orders, yielding 61,099 orders from 14,680 customers.
- **Cohorts:** three non-overlapping six-month outcome windows beginning in 2024 H1.
- **Clustering:** four K-Means segments using transformed recency, frequency, and monetary features.
- **Prediction:** a Logistic Regression and a Random Forest were compared with a strict time-based train, validation, and test split.
- **Model selection:** validation PR-AUC, after which the selected model and threshold were evaluated once on the held-out 2025 H1 cohort.

## Results

Six-month repeat rates vary from **29.3% to 37.1%** across the three cohorts.
The selected Logistic Regression achieved a test ROC-AUC of approximately
**0.508** and PR-AUC of **0.300**. This is weak discrimination: the ranking is
close to random and is not suitable for autonomous retention decisions.

The notebook reports this negative result explicitly and presents the
Customer Value-Risk Matrix as an exploratory prioritisation example rather than
a deployable production model.

![Six-month repeat-purchase rates by cohort](assets/repeat-rate.png)

![RFM customer segments in the 2025 H1 outcome cohort](assets/rfm-segments.png)

## Reproduce the analysis

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook assignment-02-customer-segmentation.ipynb
```

Run all cells in order. The notebook searches for `data/` beside the notebook
and contains no absolute path from the original authors' computers.

## Limitations

- No exchange-rate table is supplied, so monetary modelling is restricted to USD.
- The order and item tables do not fully reconcile; product-level financial conclusions are excluded.
- Supplied customer summary fields and lifetime value are excluded from model inputs to avoid label leakage.
- Repeat purchase is a proxy for retention and does not measure intent or campaign effects.
- Customer histories overlap across cohorts, although the time-based split prevents future outcomes from entering training.

## Files

- [`assignment-02-customer-segmentation.ipynb`](assignment-02-customer-segmentation.ipynb) - executed analysis notebook
- [`requirements.txt`](requirements.txt) - Python dependencies
- [`assets/`](assets/) - selected exported figures

