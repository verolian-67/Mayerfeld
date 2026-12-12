# E-commerce Global Business Analysis

## 1. Project overview

This project analyzes four related e-commerce datasets---customers,
transactions, website sessions, and campaign touchpoints---to understand
business performance across the customer lifecycle.

The analysis is organized around five decisions:

1.  **Data reliability:** Are the datasets sufficiently complete and
    consistent to support decisions?
2.  **Sales performance:** What drives recorded sales value, purchase
    frequency, category performance, discounts, and refunds?
3.  **Customer value and retention:** Which customers repeat purchase,
    contribute value, or show signs of inactivity?
4.  **Marketing and conversion:** Which acquisition channels, campaign
    touchpoints, and website behaviors are associated with conversions
    and purchases?
5.  **Global market strategy:** Which countries and customer segments
    represent the strongest opportunities?

The aim is to turn the data into reproducible business findings and
prioritized recommendations---not to produce a separate chart for every
column.

## 2. Dataset inventory

---

Dataset Rows reported at Main grain to Important fields
intake validate

---

Customers 10,000 One row per `age`, `gender`,
`customer_id` `country`,
`acquisition_channel`,
`signup_date`,
`customer_status`,
`loyalty_tier`,
`campaign_id`,
`last_active_date`

Transactions 45,000 One row per `customer_id`,
`transaction_id`, `product_category`,
subject to `purchase_value`,
validation `discount_used`,
`purchase_date`,
`is_refunded`,
`refund_date`,
`refund_reason`

Sessions 70,100 One row per `customer_id`,
`session_id`, `pages_viewed`,
subject to `time_on_site`,
validation `device_type`,
`traffic_source`,
`session_date`,
`converted`, `bounce`,
`cart_additions`,
`checkout_started`,
`exit_page`, `browser`,
`is_logged_in`

Campaigns 10,000 One row per `customer_id`,
recorded touchpoint `campaign_id`,
or validated `touchpoint_id`,
composite key `touchpoint_date`,
`clicked`, `converted`

---

## 3. Repository structure

```text
ecommerce-global-business-analysis/
├── .venv
├── data/
│   ├── raw/
│   └── processed/
├── figures
├── reports/
|   ├── findings.md
|   └── figures/
├── src/
│   ├── campaign_analysis.ipynb
│   ├── customers_analysis.ipynb
│   ├── data_preprocessing.ipynb
│   ├── data_quality.ipynb
│   ├── session_analysis.ipynb
|   ├── statistical_analysis.ipynb
│   └── t_performance.ipynb
├── .gitignore
├── README.md
├── requirements.txt
└── virtual_env.txt
```

Example environment setup:

```bash
python -m venv .venv

# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

A starting `requirements.txt` may include `pandas`, `numpy`,
`matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`,
`jupyter`, and a database driver appropriate to the selected SQL engine.
Keep dependencies limited to those actually used.
