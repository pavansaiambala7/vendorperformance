# Vendor Performance Analysis

End-to-end vendor performance, inventory, and sales profitability analysis pipeline combining Python, SQLite, Jupyter Notebooks, and Power BI.

## Project Structure
- `ingestion_db.py`: Loads raw CSV datasets into SQLite (`inventory.db`).
- `get_vendor_summary.py`: Aggregates purchase, sales, and freight tables into `vendor_sales_summary`.
- `Exploratory Data Analysis.ipynb`: Initial data exploration, schema checks, and outlier inspection.
- `Vendor Performance Analysis.ipynb`: Statistical analysis, brand/vendor profitability, and hypothesis testing.
- `vendor_sales_summary.csv`: Cleaned summary dataset used for analysis and BI reporting.
- `vendor_performance.pbix`: Interactive Power BI dashboard for executive reporting.

## Key Metrics
- **Gross Profit**: `TotalSalesDollars - TotalPurchaseDollars`
- **Profit Margin (%)**: `(GrossProfit / TotalSalesDollars) * 100`
- **Stock Turnover**: `TotalSalesQuantity / TotalPurchaseQuantity`
- **Sales-to-Purchase Ratio**: `TotalSalesDollars / TotalPurchaseDollars`

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Place raw CSV files inside a `data/` directory and run ingestion:
   ```bash
   python ingestion_db.py
   ```
3. Build the cleaned vendor summary table:
   ```bash
   python get_vendor_summary.py
   ```
4. Open the notebooks or `vendor_performance.pbix` to explore results.

## Business Objectives
- Identify high-performing and underperforming vendors by sales and margin.
- Analyze bulk purchasing efficiency and unit cost reductions.
- Evaluate inventory turnover and unsold capital tied up in slow-moving stock.

## Data Pipeline Architecture
1. **Ingestion (`ingestion_db.py`)**: Reads raw CSVs from `data/` and writes tables into `inventory.db`.
2. **Transformation (`get_vendor_summary.py`)**: Joins `purchases`, `purchase_prices`, `sales`, and `vendor_invoice` using SQL CTEs.
3. **Cleaning & Feature Engineering**: Handles missing values, trims text fields, and derives profitability and turnover KPIs.
4. **Reporting**: Outputs `vendor_sales_summary` to SQLite/CSV for Python notebooks and Power BI.

## Tech Stack
- **Python**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `sqlalchemy`
- **Database**: SQLite
- **Notebooks**: Jupyter
- **BI**: Power BI Desktop

## License
This project is for portfolio and analytical demonstration purposes.
