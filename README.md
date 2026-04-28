# Vendor Performance Analysis System

## Description
A comprehensive end-to-end data analytics project designed to evaluate and optimize vendor performance. The system automates the ingestion of raw sales, purchase, and inventory data into a structured SQLite database, performs advanced data transformations to calculate key performance indicators (KPIs), and provides actionable insights through statistical analysis and interactive visualizations.

## Key Features
- **Automated Data Pipeline:** Streamlined ingestion of CSV datasets into a central SQLite data warehouse.
- **Advanced Metric Calculation:** Computes critical business KPIs including Gross Profit, Profit Margin, Stock Turnover, and Sales-to-Purchase ratios.
- **Statistical Insights:** Employs SciPy for hypothesis testing (T-tests) to validate performance differences between vendors.
- **Exploratory Data Analysis (EDA):** Detailed Jupyter Notebooks for deep dives into inventory trends and product pricing optimization.
- **Professional Reporting:** High-fidelity visual reports via Power BI (`.pbix`) and static PDF summaries.

## Setup Instructions

### Prerequisites
- Python 3.8+
- Power BI Desktop (to view `.pbix` files)

### Installation
1. Clone the repository to your local machine.
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy sqlalchemy matplotlib seaborn scipy
   ```

### How to Run
1. **Prepare Data:** Create a `data/` folder in the root directory and place your raw CSV files (`purchases.csv`, `sales.csv`, `vendor_invoice.csv`, etc.) inside it.
2. **Ingest Data:** Run the ingestion script to create the SQLite database:
   ```bash
   python ingestion_db.py
   ```
3. **Generate Summaries:** Run the summary script to process the raw data into vendor-level insights:
   ```bash
   python get_vendor_summary.py
   ```
4. **Analyze:** Open `Vendor Performance Analysis.ipynb` or `Exploratory Data Analysis.ipynb` in Jupyter to explore the results.
5. **Visualize:** Open `vendor_performance.pbix` in Power BI Desktop for interactive dashboards.
