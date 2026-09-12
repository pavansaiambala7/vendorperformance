# Vendor Performance Analysis

End-to-end vendor performance, inventory, and sales profitability analysis pipeline.

## Project Structure
- `ingestion_db.py`: Loads raw CSV datasets into SQLite (`inventory.db`).
- `get_vendor_summary.py`: Aggregates purchase, sales, and freight tables into `vendor_sales_summary`.
- `Exploratory Data Analysis.ipynb`: Initial data exploration, schema checks, and outlier inspection.
- `Vendor Performance Analysis.ipynb`: Statistical analysis, brand/vendor profitability, and hypothesis testing.
- `vendor_sales_summary.csv`: Cleaned summary dataset used for analysis and BI reporting.

## Key Metrics
- **Gross Profit**: `TotalSalesDollars - TotalPurchaseDollars`
- **Profit Margin (%)**: `(GrossProfit / TotalSalesDollars) * 100`
- **Stock Turnover**: `TotalSalesQuantity / TotalPurchaseQuantity`
- **Sales-to-Purchase Ratio**: `TotalSalesDollars / TotalPurchaseDollars`
