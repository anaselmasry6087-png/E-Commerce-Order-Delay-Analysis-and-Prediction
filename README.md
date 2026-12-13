# DEPI Final Project — E-Commerce (Olist) Dashboard

DEPI final project analysing the Olist e-commerce dataset, combining
SQL Server, Python (machine learning + Gradio interface), and Power BI.

## Contents

| File / Folder | Description |
|---|---|
| `project depi _V05  fi.pbix` | Power BI dashboard for the project |
| `Pyhton.py` | Order delay prediction model and Gradio web interface (originally a Google Colab notebook) |
| `Sql.txt` | SQL Server script (`USE DEPI;`) — dashboard queries, KPIs and practice queries |
| `data/` | Olist CSV datasets (customers, orders, order items, payments, reviews, products, sellers, geolocation, category translation) |

## Notes

- The SQL script assumes a database named `DEPI` already exists.
- `Pyhton.py` was written for Google Colab: set `DATA_FOLDER` to the folder
  containing the CSV files in `data/` before running it outside Colab.
