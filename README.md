# E-commerce Global Business Analysis

> **Project status:** Analysis framework and reporting template. Replace
> every `TODO`, `[INSERT ...]`, and placeholder result with validated
> outputs after running the notebooks and SQL scripts. Do not report
> figures until they have been calculated from the source data.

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

### Data caveats to resolve

- Confirm whether each proposed key is unique and document the actual
  grain.
- `refund_date` is reported as `float64`. Inspect sample values and
  determine whether they are Excel serial dates, timestamps, or
  another representation before conversion.
- `discount_used` indicates discount usage, not discount amount or
  discount percentage.
- The campaign table does not report spend or impressions.
  Conventional click-through rate, customer acquisition cost, return
  on ad spend, and marketing ROI cannot be calculated from the
  available fields alone.
- No explicit refund amount, cost of goods, margin, shipping cost, or
  operating cost is listed. Exact net sales and profitability
  therefore cannot be established from these fields alone.
- Session and transaction records do not share a session-to-order
  identifier. Customer-level association is possible, but exact
  session-attributed sales and precise journey reconstruction are not
  guaranteed.
- Current customer status and loyalty tier may not describe historical
  status at the time of each transaction.
- The observation window and completeness of historical records must
  be checked before interpreting retention, churn, or lifetime value.

## 3. Repository structure

```text
ecommerce-global-business-analysis/
├── README.md
├── data/
│   ├── raw/                         # Original files; do not overwrite
│   └── processed/                   # Cleaned files and analysis-ready tables
├── notebooks/
│   ├── 01_data_quality.ipynb
│   ├── 02_sales_and_refunds.ipynb
│   ├── 03_customer_value_and_retention.ipynb
│   ├── 04_website_conversion.ipynb
│   ├── 05_campaign_effectiveness.ipynb
│   ├── 06_global_markets_and_customer_360.ipynb
│   └── 07_statistical_and_advanced_analysis.ipynb
├── sql/
│   ├── 00_profile_and_quality.sql
│   ├── 01_sales_and_refunds.sql
│   ├── 02_customer_value.sql
│   ├── 03_sessions_and_funnel.sql
│   ├── 04_campaigns.sql
│   └── 05_cross_dataset_markets.sql
├── src/
│   ├── __init__.py
│   ├── load_data.py
│   ├── clean_data.py
│   ├── feature_engineering.py
│   ├── kpis.py
│   └── validation.py
├── reports/
│   ├── findings.md
│   └── figures/
├── tableau/
│   └── ecommerce_global_business.twbx
├── requirements.txt
└── .gitignore
```

Keep raw source files unchanged. Store credentials, private customer
data, and large raw datasets outside public repositories. If the source
files are sensitive, commit only synthetic examples or instructions for
obtaining the data.

## 4. Analytical workflow

1.  Preserve raw files and record their source, extraction date, and
    expected grain.
2.  Profile data types, missing values, duplicates, category values,
    date ranges, and key coverage.
3.  Clean and validate each dataset without silently deleting
    questionable records.
4.  Define KPI formulas and denominators before comparing groups.
5.  Build transaction-, session-, campaign-, and customer-level
    summaries separately.
6.  Validate join cardinality and reconcile row counts and totals before
    and after every merge.
7.  Answer the primary questions in their assigned notebooks and SQL
    scripts.
8.  Use statistical analysis when it adds evidence beyond descriptive
    differences.
9.  Publish the same validated KPI definitions in Tableau.
10. Write recommendations that connect a measured finding to a practical
    business action.

## 5. Notebook plan: questions, methods, and deliverables

### Notebook 01 --- Data quality and integration readiness

**Purpose:** Establish whether the four datasets can safely support
analysis.

**Questions to answer** - Are the proposed primary keys unique? - How
many missing, duplicate, invalid, and unmatched records exist? - Are
dates parsed correctly and do their ranges overlap? - Are binary
indicators valid and consistently encoded? - Are transaction values
plausible, and are refund fields internally consistent? - What
proportion of records in each fact table maps to a known customer? - Do
campaign IDs and touchpoint IDs have consistent meanings across
tables? - What join keys and grains are safe for later analyses?

**Methods** - Row counts, distinct key counts, duplicate checks, null
rates, date-range checks, category-frequency checks, flag validation,
outlier review, referential-integrity checks. - Record all assumptions
and unresolved issues in a data-quality table.

**Deliverables** - Data-quality summary table. - Cleaning log and data
dictionary. - Validated analysis-ready datasets. - Join-cardinality
report and documented caveats.

**Completion criteria:** No business KPI is published until its input
fields and denominator are validated.

### Notebook 02 --- Sales, categories, discounts, and refunds

**Primary dataset:** Transactions.

**Questions to answer** - What are total recorded purchase value,
transaction count, and average transaction value? - How do transaction
volume and recorded purchase value change over time? - Which product
categories contribute the most transaction value and orders? - Are sales
changes explained by transaction volume, average value, or both? - What
proportion of transactions is marked as refunded? - Which categories and
refund reasons are associated with the most refunds? - How does discount
usage relate to transaction value and refund incidence? - Are there
material differences by month, weekday, or product category?

**Methods** - Monthly/weekly aggregates, distributions and percentiles,
category ranking, Pareto/concentration analysis, refund-rate comparison,
discount-user versus non-user comparisons. - Confidence intervals or
suitable tests for selected comparisons in Notebook 07.

**Deliverables** - Sales trend table. - Category performance table. -
Refund and discount analysis. - Definitions of gross recorded value and
any refund-adjusted proxy.

**Do not claim:** profit, exact net sales, discount ROI, or the causal
effect of discounts without the required cost, refund-amount,
discount-amount, or experimental data.

### Notebook 03 --- Customer value, segmentation, and retention

**Primary datasets:** Customers and transactions; session/campaign
summaries only when needed.

**Questions to answer** - What does the customer base look like by
country, age band, gender, acquisition channel, status, and loyalty
tier? - Which segments have the highest observed transaction value and
purchase frequency? - What share of purchasing customers place more than
one transaction? - How long is the observed interval from signup to
first purchase and between first and second purchases? - Which signup or
first-purchase cohorts return to purchase in later periods? - Which
customers have high historical value but have not purchased recently? -
How do RFM segments differ across countries and acquisition channels? -
Which customer groups should be considered for retention or
reactivation?

**Methods** - Customer-level aggregation, signup and first-purchase
cohorts, RFM segmentation, repeat-purchase metrics, recency analysis,
segment comparisons. - Use a fixed analysis cutoff date and comparable
observation windows.

**Deliverables** - Customer profile and value segment tables. - Cohort
retention matrix. - RFM segment definitions and counts. - Reactivation
candidate criteria.

**Caveat:** Observed historical spend is not true predictive lifetime
value. Churn labels need a documented inactivity threshold and
sufficient follow-up time.

### Notebook 04 --- Website engagement and conversion

**Primary dataset:** Sessions.

**Questions to answer** - How does session volume change over time? -
Which traffic sources, devices, browsers, and login states have the
strongest session conversion rates? - How do time on site and pages
viewed relate to conversion? - What proportion of sessions contains cart
additions and checkout starts? - Where is the largest apparent drop
between cart, checkout, and conversion indicators? - Which exit pages
are most common in non-converting sessions? - Which device/source
combinations have enough volume and a weak conversion rate to
investigate?

**Methods** - Session-level rates, distributions, funnel tables, segment
comparisons, trend analysis, minimum sample-size rules. - Verify the
semantic meaning of `converted`, `bounce`, `cart_additions`, and
`checkout_started` before defining funnel stages.

**Deliverables** - Session KPI table. - Funnel summary with explicit
denominators. - Device/source/browser comparison. - Ranked UX
investigation candidates.

**Caveat:** These are session-level indicators, not page-event logs. The
data does not prove exact event order or why an individual abandoned a
purchase.

### Notebook 05 --- Campaign effectiveness

**Primary dataset:** Campaigns; customer and transaction summaries for
downstream outcomes.

**Questions to answer** - How many customers, campaigns, and touchpoints
are recorded? - Which campaigns have the most clicks and recorded
conversions? - What are the click and conversion rates using explicitly
defined denominators? - Which campaigns show high recorded clicks but
low recorded conversion? - How do campaign outcomes vary over time and
by customer country or acquisition channel? - Are campaign-associated
customers different in observed purchase frequency, value, refunds, or
repeat purchasing? - Do touchpoints occur before a customer's first
recorded purchase, and what is the observed time interval?

**Methods** - Campaign-level and customer-level aggregation, time-window
analysis, click/conversion cross-tabs, downstream customer outcomes. -
Deduplicate customers when the question is about people rather than
touchpoint records.

**Deliverables** - Campaign scorecard with volume and rate metrics. -
Campaign-associated customer outcomes. - Attribution assumptions and
limitations.

**Caveat:** No impressions or spend are supplied. Do not label clicks
divided by touchpoints as conventional CTR. A purchase after a
touchpoint is association, not proof of incremental campaign impact.

### Notebook 06 --- Global markets and customer 360

**Primary datasets:** All four, joined through validated customer-level
summaries.

**Questions to answer** - Which countries contribute the most registered
customers, purchasing customers, transactions, and recorded purchase
value? - Which markets have strong repeat purchasing and relatively low
refund incidence? - Which acquisition channels are associated with
higher observed customer value in each country? - Which customer
segments combine high engagement, purchasing, and repeat behavior? -
Which groups show high session activity but no recorded purchase? -
Which market/segment combinations are the strongest candidates for
growth or retention tests?

**Methods** - Aggregate each fact table to customer grain first, then
join summaries to the customer table. - Compare absolute volume and
normalized rates; show sample sizes. - Standardize follow-up periods for
cohort comparisons and distinguish missing activity from zero activity.

**Deliverables** - Country scorecard. - Customer 360 analytical table. -
Market opportunity matrix. - Ranked, evidence-based recommendations.

**Caveat:** A customer's country is the profile country, not necessarily
the shipping, billing, or session location.

### Notebook 07 --- Statistical testing and advanced analysis

**Purpose:** Test a small number of high-value hypotheses selected from
the earlier notebooks.

**Recommended questions** - Is the observed conversion-rate difference
between two important traffic sources statistically distinguishable? -
Is average transaction value different between discount-flag groups, and
how large is the difference? - Are refund rates associated with product
category or discount usage? - Are repeat-purchase rates different across
acquisition channels or countries? - Do engagement measures add
predictive value for session conversion after accounting for device and
traffic source? - Can historical features predict future purchasing or
inactivity on a time-separated test set?

**Methods** - Confidence intervals and effect sizes alongside
p-values. - Two-proportion tests for binary outcomes where assumptions
are met. - Welch's t-test for mean comparisons when appropriate;
Mann--Whitney or bootstrap approaches for skewed data where suitable. -
Chi-square tests for categorical associations, with exact or alternative
methods for sparse cells. - Logistic regression for binary outcomes;
time-aware train/test splits for prediction. - Correct for multiple
comparisons when many hypotheses are tested.

**Deliverables** - Hypothesis register with rationale, metric, test,
effect size, confidence interval, p-value, and business
interpretation. - Model evaluation and leakage checks if predictive work
is included. - Explicit distinction between association and causation.

Do not run every possible test. Preselect a manageable set of
hypotheses, state them before testing, and focus on business importance
as well as statistical significance.

## 6. SQL plan

Use SQL to demonstrate that key metrics can be reproduced independently
of pandas. Adjust date functions and data types for the database being
used (for example PostgreSQL, MySQL, BigQuery, or SQLite).

---

SQL file Expected content

---

`00_profile_and_quality.sql` Row counts, distinct keys, null
counts, duplicate checks, valid
flag values, unmatched foreign keys

`01_sales_and_refunds.sql` Monthly sales, transaction counts,
average transaction value, category
performance, discount and refund
rates

`02_customer_value.sql` Customer purchase frequency,
observed value, repeat purchase
rate, first/last purchase, customer
segments

`03_sessions_and_funnel.sql` Traffic-source/device conversion,
bounce, cart and checkout rates,
exit-page summaries

`04_campaigns.sql` Touchpoint volume, clicks, recorded
conversions, campaign scorecards
and time trends

`05_cross_dataset_markets.sql` Country metrics and customer-level
integration using pre-aggregated
fact summaries

---

### SQL rules

- Define the grain of every output table in a comment.
- Use `COUNT(DISTINCT ...)` where the metric is a distinct entity.
- Calculate ratios using explicit denominators and safe division
  (`NULLIF` or equivalent).
- Do not join raw transactions to raw sessions on `customer_id` and
  then sum purchase values.
- Validate row counts and sums before and after joins.
- Keep null/unknown groups visible during quality review.
- Store the canonical definition of each KPI in one place and reuse
  it.

## 7. Statistical analysis framework

Use statistical analysis to quantify uncertainty and the size of
differences---not simply to produce p-values.

---

Business Outcome Candidate method Report
comparison

---

Session Binary conversion Two-proportion test or Rate difference,
conversion by logistic regression confidence
traffic source interval, sample
size

Transaction value Numeric, often Descriptive Mean/median
by discount flag skewed distribution, Welch test difference and
or bootstrap interval

Refund flag by Binary by Chi-square test or Rates, effect
product category category logistic regression size, confidence
interval

Repeat purchasing Binary Proportion comparison or Repeat rate and
by acquisition logistic regression adjusted
channel association

Engagement and Binary outcome, Logistic regression Odds ratios,
conversion numeric intervals, model
predictors diagnostics

Monthly recorded Time series Trend Forecast error
sales decomposition/forecast and uncertainty
only if history is  
 adequate

Future inactivity Time-dependent Time-aware Out-of-time
outcome classification or performance and
survival analysis calibration

---

For each analysis, document: 1. The business question and hypothesis. 2.
The unit of analysis and eligible population. 3. The outcome,
predictors, and denominator. 4. Data exclusions and missing-data
handling. 5. Method assumptions and diagnostic checks. 6. Effect size
and uncertainty. 7. Business interpretation and limitations.

## 8. Python `src/` responsibilities

The `src/` folder should contain reusable functions, not
notebook-specific narrative or copied cells.

### `load_data.py`

**Expected responsibilities** - Read source files from configurable
paths. - Check that required files exist and expected columns are
present. - Return raw DataFrames without silently changing their
meaning. - Optionally log row counts and source filenames.

**Expected functions** - `load_customers(path)` -
`load_transactions(path)` - `load_sessions(path)` -
`load_campaigns(path)`

### `clean_data.py`

**Expected responsibilities** - Normalize column names and documented
category labels. - Parse date fields using known formats and report
failed conversions. - Standardize validated binary indicators. - Apply
documented missing-value policies. - Flag invalid values and duplicates;
do not silently discard them. - Return cleaned data and/or a cleaning
report.

**Expected functions** - `standardize_columns(df)` -
`parse_dates(df, date_columns)` - `validate_binary_column(df, column)` -
`build_missingness_report(df)` -
`build_duplicate_report(df, key_columns)`

### `validation.py`

**Expected responsibilities** - Validate uniqueness and expected
grain. - Check foreign-key coverage. - Validate join cardinality and
row-count reconciliation. - Check date ranges, value ranges, and logical
constraints. - Fail loudly when an assumed one-to-one merge is not
one-to-one.

**Expected functions** - `validate_unique_key(df, key)` -
`validate_foreign_key(child, parent, key)` -
`validate_binary_values(df, columns)` -
`validate_merge(left, right, keys, expected_relationship)` -
`profile_dataset(df)`

### `feature_engineering.py`

**Expected responsibilities** - Create transaction summaries by
customer. - Create session summaries by customer. - Create campaign
summaries by customer. - Calculate recency, frequency, monetary
features, cohorts, and time intervals. - Keep separate functions for
transaction-, session-, campaign-, and customer-level outputs. - Avoid
merging raw fact tables in ways that multiply rows.

**Expected functions** -
`build_transaction_features(transactions, as_of_date)` -
`build_session_features(sessions)` -
`build_campaign_features(campaigns)` -
`build_customer_features(customers, transaction_features, session_features, campaign_features)` -
`build_rfm_features(transactions, as_of_date)`

### `kpis.py`

**Expected responsibilities** - Calculate documented KPI formulas
consistently. - Make denominators explicit. - Return tidy summary tables
suitable for notebooks, SQL reconciliation, and Tableau. - Handle zero
denominators and unknown values transparently. - Distinguish recorded
sales value from estimated refund-adjusted proxies.

**Expected functions** - `calculate_sales_kpis(transactions)` -
`calculate_refund_kpis(transactions)` -
`calculate_session_kpis(sessions)` -
`calculate_campaign_kpis(campaigns)` -
`calculate_repeat_purchase_rate(transaction_features)`

### Source-code standards

- Use docstrings describing inputs, outputs, assumptions, and grain.
- Avoid hard-coded local paths; use function arguments or
  configuration.
- Keep transformations deterministic and testable.
- Add unit tests for critical calculations and edge cases.
- Use notebooks for exploration and explanation; import reusable
  functions from `src/`.
- Never overwrite raw source data.
- Save analysis outputs with clear names and documented schemas.

## 9. Tableau dashboard specification

Build six dashboards using validated outputs. Tableau should focus on
business decisions, not repeat every exploratory notebook chart.

### Dashboard 1 --- Executive overview

- KPI tiles: recorded purchase value, transactions, average
  transaction value, purchasing customers, session conversion rate,
  refund transaction rate.
- Monthly trend: recorded purchase value and transaction count.
- Category and country rankings.
- Filters: date range, country, product category, acquisition channel
  where valid.

### Dashboard 2 --- Sales and refunds

- Monthly recorded sales trend.
- Category contribution and ranking.
- Transaction value distribution.
- Refund rate and refund-associated value by category/reason.
- Discount usage and related purchase/refund outcomes.

### Dashboard 3 --- Customer value and retention

- Customer counts by tier, country, and acquisition channel.
- Repeat-purchase rate and observed value by segment.
- Cohort retention heatmap.
- RFM segment distribution.
- High-value inactive customer table.

### Dashboard 4 --- Website conversion

- Session conversion by source and device.
- Cart, checkout, and conversion indicators with explicit
  denominators.
- Engagement distributions.
- Exit-page summary for non-converting sessions.
- Sample-size indicators to discourage decisions from small groups.

### Dashboard 5 --- Campaign performance

- Touchpoint, click, and recorded conversion volume.
- Campaign comparison using valid denominators.
- Time trends.
- Campaign-associated customer purchasing and refund outcomes.
- Clear note that association does not establish incremental impact.

### Dashboard 6 --- Global markets

- Country-level registered customers, purchasing customers, recorded
  value, repeat purchasing, session conversion, and refund rates.
- Country comparison table with sample sizes.
- Market opportunity matrix (value, growth, retention, and risk).
- Use map views only when country fields are sufficiently
  standardized.

### Tableau standards

- Use consistent definitions, date filters, and number formats.
- Label currency and specify whether values are in local or common
  currency; currency conversion is not possible unless currencies and
  exchange rates are available.
- Show denominators or sample sizes alongside rates.
- Avoid dual axes unless necessary and clearly labeled.
- Use tooltips to define KPIs and disclose limitations.
- Reconcile key dashboard totals against SQL and Python outputs.

## 10. KPI dictionary

Complete and maintain this table as definitions are validated.

---

KPI Definition Data source Final value

---

Registered Distinct customer IDs Customers `[INSERT]`
customers in customer table

Recorded purchase Sum of valid Transactions `[INSERT]`
value `purchase_value`

Transaction count Distinct valid Transactions `[INSERT]`
transaction IDs

Average transaction Recorded purchase Transactions `[INSERT]`
value value / distinct  
 transactions

Purchasing Distinct customers Transactions `[INSERT]`
customers with at least one  
 valid transaction

Repeat-purchaser Purchasing customers Transactions `[INSERT]`
rate with at least two  
 transactions /  
 purchasing customers

Refund transaction Eligible refunded Transactions `[INSERT]`
rate transactions /  
 eligible transactions

Refund-associated Value of transactions Transactions `[INSERT]`
value rate marked refunded /  
 total recorded  
 purchase value

Session conversion Converted eligible Sessions `[INSERT]`
rate sessions / eligible  
 sessions

Bounce rate Bounced eligible Sessions `[INSERT]`
sessions / eligible  
 sessions

Cart-session rate Sessions with Sessions `[INSERT]`
`cart_additions > 0` /  
 eligible sessions

Checkout-start rate Checkout-started Sessions `[INSERT]`
eligible sessions /  
 eligible sessions

Campaign recorded Converted eligible Campaigns `[INSERT]`
conversion rate campaign records /  
 eligible campaign  
 records

Observed value per Recorded transaction Transactions + `[INSERT]`
purchasing customer value / purchasing Customers  
 customers for a  
 defined period

---

**Definition note:** A session-level conversion rate and a
customer-level purchasing rate are different measures. Refund-associated
value is not necessarily the cash refunded. Do not use `net sales`
unless actual refund amounts or an explicitly labeled proxy are
available.

## 11. Results and findings --- complete after analysis

Do not fill these sections from assumptions. Replace placeholders with
verified values and link each claim to a notebook, query, or dashboard.

### 11.1 Data quality

- Records validated: `[INSERT]`
- Duplicate key findings: `[INSERT]`
- Missingness findings: `[INSERT]`
- Unmatched customer records: `[INSERT]`
- Date and refund-field decisions: `[INSERT]`
- Remaining data limitations: `[INSERT]`

### 11.2 Sales and refunds

- Recorded purchase value: `[INSERT]`
- Transaction count and average transaction value: `[INSERT]`
- Strongest category by recorded value: `[INSERT]`
- Sales trend and period compared: `[INSERT]`
- Refund transaction rate and leading refund reasons: `[INSERT]`
- Discount-use findings: `[INSERT]`

### 11.3 Customer value and retention

- Largest customer segments: `[INSERT]`
- Highest-value segment and metric used: `[INSERT]`
- Repeat-purchaser rate: `[INSERT]`
- Strongest cohort/retention finding: `[INSERT]`
- Reactivation opportunity: `[INSERT]`

### 11.4 Website conversion

- Session conversion rate: `[INSERT]`
- Strongest source/device segment with sample size: `[INSERT]`
- Largest validated funnel drop-off: `[INSERT]`
- Exit-page or UX opportunity: `[INSERT]`

### 11.5 Campaigns

- Highest recorded click/conversion volume: `[INSERT]`
- Best conversion rate using the defined denominator: `[INSERT]`
- Campaign-associated downstream purchase finding: `[INSERT]`
- Attribution limitations: `[INSERT]`

### 11.6 Global markets

- Leading market by customer count: `[INSERT]`
- Leading market by recorded purchase value: `[INSERT]`
- Strong retention or repeat-purchase market: `[INSERT]`
- Market with an actionable issue or opportunity: `[INSERT]`

### 11.7 Statistical evidence

For each selected hypothesis, report: - Hypothesis: `[INSERT]` - Sample
sizes: `[INSERT]` - Effect size and confidence interval: `[INSERT]` -
Test and p-value, if appropriate: `[INSERT]` - Practical business
interpretation: `[INSERT]`

## 12. Recommendations register

Prioritize recommendations using measured impact, confidence, effort,
and risk.

---

Priority Evidence-based finding Proposed action KPI to monitor Owner Status

---

1 `[INSERT VERIFIED FINDING]` `[INSERT ACTION]` `[INSERT KPI]` `[INSERT]` Proposed

2 `[INSERT VERIFIED FINDING]` `[INSERT ACTION]` `[INSERT KPI]` `[INSERT]` Proposed

3 `[INSERT VERIFIED FINDING]` `[INSERT ACTION]` `[INSERT KPI]` `[INSERT]` Proposed

---

Recommendations should specify the target segment, proposed
intervention, expected mechanism, measurement window, and success
metric. Where causality is uncertain, recommend a controlled test rather
than claiming a guaranteed outcome.

## 13. Reproducibility and execution

1.  Place the source data in `data/raw/` or update the configured paths.
2.  Create and activate a virtual environment.
3.  Install dependencies from `requirements.txt`.
4.  Run Notebook 01 and resolve data-quality issues first.
5.  Run Notebooks 02--06 and export validated summary tables.
6.  Run Notebook 07 only after selecting hypotheses and defining
    outcomes.
7.  Execute SQL scripts against the chosen database and reconcile
    results with Python.
8.  Connect Tableau to the approved summary tables or analysis-ready
    dataset.
9.  Update the KPI dictionary, results sections, and recommendation
    register.
10. Record the run date, source version, analysis cutoff date, and any
    assumptions.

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

## 14. Definition of done

The project is ready for presentation when:

- All four datasets have a documented grain and data-quality report.
- Important keys, date fields, flags, and refund semantics have been
  validated.
- No raw fact-table join inflates counts or sales.
- Each primary business question has a reproducible output and
  interpretation.
- Key metrics reconcile between Python, SQL, and Tableau.
- Statistical tests include effect sizes and uncertainty where
  relevant.
- The final recommendations are traceable to evidence.
- Every placeholder in the final results section is either replaced
  with a validated finding or explicitly marked as not available.
- Limitations are disclosed, and no unsupported claim of profit, ROI,
  or causal marketing impact is made.

## 15. Final project statement

This project provides a structured view of e-commerce performance across
customer acquisition, website engagement, purchasing, refunds,
retention, and global markets. The final conclusions will be based on
validated calculations from the four source datasets. Business
recommendations will distinguish descriptive patterns, statistical
associations, and causal evidence, with the goal of identifying
measurable opportunities for improved customer experience and
sustainable growth.
