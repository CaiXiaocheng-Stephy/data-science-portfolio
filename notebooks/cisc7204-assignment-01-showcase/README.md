# CISC7204 Assignment 01: E-Commerce Sales and Customer Analytics

**Author:** Cai Xiaocheng (MC651373)  
**Course:** CISC7204 Data Science, University of Macau

This repository presents an executed Python notebook that examines how customer
characteristics and purchasing behaviours are associated with e-commerce sales
performance. The analysis is observational and does not infer causal effects.

## Research question

How are customer characteristics and purchasing behaviours associated with
sales performance on the e-commerce platform?

## Data

- **Dataset:** [E-Commerce Sales Analytics Dataset](https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics)
- **Publisher:** Shair Khan
- **Licence:** CC0 Public Domain
- **Coverage:** 1 January 2021 to 31 December 2025
- **Region:** Global e-commerce

The raw CSV files are not redistributed in this repository. Download the five
source files from Kaggle and place them in a local `data/` folder:

| File | Rows | Role |
|---|---:|---|
| `ecommerce_sales_customer_analytics_150k.csv` | 138,116 | Order-level analysis |
| `customer_master.csv` | 25,000 | Customer-key validation |
| `order_items.csv` | 397,569 | Order-item reconciliation |
| `product_catalog.csv` | 1,175 | Product-key validation |
| `dataset_statistics.csv` | 1 | Published summary metadata |

## Analysis scope

- The order table contains 138,116 unique order IDs and passes all key-coverage checks.
- Completed and paid orders total 102,253.
- The comparable monetary cohort contains 61,099 completed, paid, USD orders from 14,680 customers.
- USD realised net sales are $74,968,389.31, with a weighted profit margin of 39.43%.
- Order-level and item-level totals differ for 11,226 orders. Product-level financial conclusions are therefore excluded until that difference is understood.

## Selected findings

Consumer customers form the largest segment. Average realised sales per
customer are similar across the supplied segments, ranging from $4,984.95 to
$5,142.15. The South region leads by total USD realised sales, while the West
has the highest average sales per customer. This demonstrates why scale and
customer value should be reported separately.

![Monthly realised sales and average order value](assets/monthly-sales.png)

![Customer counts and average realised sales by segment](assets/customer-segments.png)

## Reproduce the analysis

1. Download the five CSV files from Kaggle into `data/`.
2. Create and activate a Python environment.
3. Install the dependencies and open the notebook.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook assignment-01-ecommerce-analysis.ipynb
```

Run all cells in order. The notebook reads only `data/` or a nearby data folder
and contains no absolute path from the original author's computer.

## Limitations

- No exchange-rate table is supplied, so monetary comparisons use the USD cohort only.
- Several customer fields are derived from order history and should not be read as independent causal drivers.
- The order and item tables do not fully reconcile, so product-level revenue and profit are not analysed.
- The dataset generation and field-definition documentation are limited.

## Files

- [`assignment-01-ecommerce-analysis.ipynb`](assignment-01-ecommerce-analysis.ipynb) - executed analysis notebook
- [`requirements.txt`](requirements.txt) - Python dependencies
- [`assets/`](assets/) - selected exported figures

