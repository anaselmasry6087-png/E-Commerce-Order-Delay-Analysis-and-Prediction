<div align="center">

# DEPI Final Project — E-Commerce Performance Dashboard

**Olist Brazilian E-Commerce Marketplace · Jan 2017 – Aug 2018**

An end-to-end analytics project combining a **Power BI dashboard**, **SQL Server** analysis,
and a **Python machine-learning model** that predicts late deliveries and explains their impact on revenue and customer satisfaction.

<br>

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Olist-0F7A8A?style=for-the-badge)

</div>

<br>

![Dashboard Home](images/dashboard-home.png)

<div align="center">

| Total Revenue | Total Orders | Late Delivery Rate | Late Orders |
|:---:|:---:|:---:|:---:|
| **$16.01M** | **99K** | **8.11%** | **7,826** |
| ▲ 20.0% vs last year | ▲ 118.9% vs last year | of delivered orders | avg. delay 10.6 days |

</div>

---

## Dashboard Preview

### Home

Navigation page with the headline KPIs and shortcuts to every dashboard page.

![Home page](images/dashboard-home.png)

### Executive Overview

Revenue and order KPIs with growth vs last year, monthly revenue trend, orders by year,
payment methods, and the top 10 states by revenue. Filters: **State · Year · Category**.

![Executive Overview page](images/dashboard-overview.png)

### Orders

Order volume by month, delivery status, and the busiest customer states.
Filters: **Category · State · Year**.

![Orders page](images/dashboard-orders.png)

### Delivery Performance

Late orders, late rate over time, worst states by late rate and delivery time,
and the impact of delays on review scores. Filters: **Category · State · Year**.

![Delivery page](images/dashboard-delivery.png)

### Products, Sellers & Customer

Top product categories, seller states, customer satisfaction distribution, and customers by state.
Filters: **Category · State · Year**.

![Products, Sellers and Customer page](images/dashboard-customer.png)

---

## Dashboard Pages

| Page | What it answers | SQL queries |
|---|---|---|
| **Home** | Where to start — headline KPIs and page navigation | — |
| **Executive Overview** | How is the business performing? Revenue cards, monthly revenue, orders by year, payment methods, top 10 states by revenue | 1.1 – 1.6 |
| **Orders** | How many orders, and where do they come from? Order cards, orders per month, delivery status, top 10 states by orders | 2.1 – 2.4 |
| **Delivery** | How late are we, where, and what does it cost in reviews? Late-rate trend, worst states, slowest states, review score by status | 3.1 – 3.5 |
| **Products & Customers** | What sells, who sells it, and how happy are customers? Top categories, seller states, satisfaction distribution, customers by state | 4.1 – 4.5 |
| **Delivery Tooltip** | Hover detail: orders grouped by delay bucket (on time, 1–3, 4–7, 8–14, 15+ days) | 5.1 |

Drill-through pages are also included for **State Details** and **Product Details**.

---

## Key Findings

- **Revenue is concentrated in São Paulo** — $6.0M of the $16.01M total (~37%). Rio de Janeiro ($2.1M) and Minas Gerais ($1.9M) follow.
- **Credit card dominates payments** — 78.3% of payment value; boleto tickets are next at 17.9%.
- **Growth accelerated in 2018** — 54K orders in Jan–Aug 2018 alone, vs 45K in all of 2017 (+118.9% vs last year).
- **8.11% of delivered orders were late** (7,826 orders), arriving on average ~10.6 days after the promised date.
- **The Northeast suffers the most delays** — Alagoas (23.9% late), Maranhão (19.7%) and Piauí (16.0%) are the worst states.
- **Delays destroy satisfaction** — late orders score **2.57/5** vs **4.29/5** for on-time orders; 54% of late-order reviews are bad (score 1–2) vs only 9% for on-time orders.
- **November is the stress test** — the peak month (Nov 2017, 7.5K orders) saw the late rate spike to ~14%, vs 3–5% in normal months.
- **Sellers are concentrated too** — São Paulo sellers account for $10.2M of sales value out of 3,095 active sellers.
- **Top category:** `health_beauty` ($1.4M), followed by `watches_gifts` ($1.3M) and `bed_bath_table` ($1.2M).
- **Cancellations are negligible** — only 0.6% of orders.

> **Recommendations:** plan stock and carrier capacity before the November peak, set more realistic
> delivery estimates for the slowest states, and review sellers with late rates above 15% — starting with carriers in Alagoas and Maranhão.

---

## Python Model & Insights

`machine_learning.py` (originally a Google Colab notebook) builds one row per delivered order, then:

1. **Predicts delay risk** — a Random Forest classifier predicts `is_late` using **only information known at purchase time** (estimated delivery days, price, freight, weight, items, purchase month/weekday, same-state flag, customer/seller state, category), so the model never sees the future. Performance is evaluated with ROC-AUC, and the decision threshold is chosen by best F1 (precision–recall) since late orders are rare.
2. **Explains the results** — a Gradio interface with two tabs: *Predict delay* (enter order details, get the late probability) and *Insights* (answers the 8 project questions below, with SHAP-based explanations and recommendations).

| # | Question |
|---|---|
| 1 | Delivery performance — how late are the orders? |
| 2 | Seller performance — which sellers have a problem? |
| 3 | Geographic — which customer states have the most delays? |
| 4 | Product — are product categories linked to delays? |
| 5 | Customer satisfaction — does delay lower the review score? |
| 6 | Revenue impact — how much revenue is linked to late orders? |
| 7 | Estimate accuracy — are estimated delivery dates correct? |
| 8 | High revenue + high delay — which sellers need management action first? |

### Dashboard Notebook (Python / Plotly)

A second notebook, [`project_depi_colab.ipynb`](project_depi_colab.ipynb), rebuilds the
**entire Power BI dashboard in Python** — every page (Overview, Orders, Delivery,
Products & Customers, Delivery Tooltip) recreated with Plotly charts using the same
numbering as the SQL queries (1.1–5.2). It mirrors the report structure exactly:
**Part 0** setup (merge tables like the data-model relationships, Year/State slicer helpers),
**Part 1** dashboard visuals, and **Part 2** extras not in the dashboard (NumPy/Pandas
practice: filtering, missing values, groupby/agg/pivot/merge, apply with lambdas,
string/date functions, collections, and error handling). Run it top-to-bottom in Colab
with `DATA_FOLDER` pointing at the `data/` CSV files.

---

## Project Structure

```
DEPI-Final-Project/
├── images/                          # Dashboard screenshots used in this README
│   ├── dashboard-home.png
│   ├── dashboard-overview.png
│   ├── dashboard-orders.png
│   ├── dashboard-delivery.png
│   └── dashboard-customer.png
├── data/                            # Olist dataset (CSV)
│   ├── olist_customers_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   └── product_category_name_translation.csv
├── project depi _V05  fi.pbix       # Power BI dashboard (5 pages + tooltip & drill-through)
├── machine_learning.py              # Delay prediction model + Gradio app (Colab notebook export)
├── project_depi_colab.ipynb         # Python (Plotly) rebuild of every dashboard page + pandas/NumPy extras
├── Sql.txt                          # SQL Server script: setup, dashboard queries & practice extras
└── README.md
```

## How to Run

### Power BI Dashboard

1. Open `project depi _V05  fi.pbix` in **Power BI Desktop**.
2. Use the sidebar (or the Home cards) to move between **Overview**, **Orders**, **Delivery**, and **Customer** pages.
3. Filter by **State**, **Year**, and **Category**; drill through from a state or category to its detail page.

### SQL Server

1. Make sure a database named **`DEPI`** exists (the script assumes it, and builds its own `DimDate` dimension).
2. Run `Sql.txt` — **Part 0** sets up tables and loads sample data only if `Customers` is empty, **Part 1** contains the dashboard queries (sections 1.x–5.x, matching the dashboard pages above), and **Part 2** holds extra practice queries not used in the dashboard.

### Python Model

Originally written for Google Colab — run it top to bottom:

```bash
pip install pandas numpy matplotlib scikit-learn shap gradio
```

1. Set `DATA_FOLDER` to the folder containing the CSV files (e.g. the `data/` folder in this repo, or your Google Drive path in Colab) and `USE_SAMPLE = False`.
2. Run all cells/sections in order: load → build one row per delivered order → train the Random Forest → evaluate (ROC-AUC, best-F1 threshold) → launch the Gradio interface.

## Tools & Technologies

| Area | Tools |
|---|---|
| Dashboard | Power BI Desktop (custom Midnight Teal & Amber theme) |
| Database & Queries | SQL Server (T-SQL), star-schema style queries with a `DimDate` dimension |
| Machine Learning | Python · scikit-learn (Random Forest) · SHAP |
| Web Interface | Gradio |
| Data | Olist Brazilian E-Commerce public dataset (9 CSV tables) |

## Notes

- **Complete months** used for the headline KPIs: **Jan 2017 – Aug 2018**, as shown on the dashboard Home page. Monetary values are shown as displayed in the dashboard.
- **Late order** definition: `order_delivered_customer_date > order_estimated_delivery_date`, computed on delivered orders only.
- The Python model uses **purchase-time features only** — delivery results are the target/labels and are never used as inputs (no data leakage).

---

<div align="center">

**DEPI Final Project** · Built by [@anaselmasry6087-png](https://github.com/anaselmasry6087-png)

</div>
