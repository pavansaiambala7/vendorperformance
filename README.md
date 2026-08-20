# Vendor Performance Analysis

End-to-end vendor performance, inventory, and sales profitability analysis pipeline.

## Project Structure
- `ingestion_db.py`: Loads raw CSV datasets into SQLite (`inventory.db`).
- `get_vendor_summary.py`: Aggregates purchase, sales, and freight tables into `vendor_sales_summary`.
- `Exploratory Data Analysis.ipynb`: Initial data exploration, schema checks, and outlier inspection.
