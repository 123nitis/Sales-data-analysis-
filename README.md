# Retail Sales Analysis & Executive Dashboard

A Python-based retail sales analysis project that explores sales performance, product and store revenue, profitability, sales trends, and a simple moving-average-based sales forecast. The analysis is performed in a Jupyter Notebook using **Pandas, NumPy, and Matplotlib**.

## Project Overview

This project analyzes a retail sales dataset to turn transaction-level data into useful business insights. It includes data preparation, key performance indicators (KPIs), time-based analysis, product and store comparisons, visualizations, and Excel report exports.

## Key Features

- **Data preparation:** Load the CSV dataset, remove duplicate rows, convert dates, and derive year, month, quarter, and weekday fields.
- **Business KPIs:** Calculate total revenue, total profit, units sold, average sale value, and profit margin.
- **Sales trend analysis:** Examine daily, monthly, and quarterly revenue patterns.
- **Growth analysis:** Calculate month-over-month percentage change in sales.
- **Store performance:** Identify top-performing stores and compare their revenue contribution.
- **Product analysis:** Find products with the highest revenue, profit, and units sold.
- **Moving averages:** Calculate 7-day and 30-day moving averages to smooth daily sales trends.
- **Basic sales projection:** Create a 30-day projection using the latest available 7-day moving average.
- **Correlation analysis:** Explore relationships among units sold, unit price, sales amount, and profit.
- **Visual dashboard:** Generate bar charts, line charts, a histogram, pie chart, heatmap, and 3D charts.
- **Excel exports:** Save monthly sales and forecast reports as Excel files.

## Tools & Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- `mpl_toolkits.mplot3d` (included with Matplotlib)
- openpyxl (Excel export engine; install if required)

## Repository Structure

```text
retail-sales-analysis/
│
├── sales_dashboard.ipynb
├── retail_sales_dataset_10000.csv
├── Monthly_Sales_Report.xlsx       # Generated when the notebook runs
├── Sales_Forecast_Report.xlsx      # Generated when the notebook runs
└── README.md
```

The dataset and generated Excel reports may be stored separately. Add the CSV to the repository only if you have permission to share it.

## Dataset

The notebook expects a CSV file with fields used by the analysis, including:

- `Date`
- `Store_ID`
- `Product_ID`
- `Sales_Value`
- `Unit_Price`
- `Units_Sold`

The notebook currently contains a local Windows file path. Update the `pd.read_csv()` line to point to your dataset location before running it. For example, if the CSV is in the same folder as the notebook:

```python
df = pd.read_csv("retail_sales_dataset_10000.csv")
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

### 2. Install dependencies

```bash
python -m pip install pandas numpy matplotlib jupyter openpyxl
```

### 3. Add the dataset

Place the CSV dataset in the project folder, then update the file path in the first notebook cell if needed.

### 4. Run the notebook

```bash
jupyter notebook
```

Open `sales_dashboard.ipynb` and run the cells from top to bottom.

## Analysis & Visualizations

The notebook creates the following analyses and charts:

1. Monthly sales trend
2. Top 10 stores by revenue
3. Top 10 products by revenue
4. Most profitable products
5. Quarterly revenue
6. Sales by weekday
7. Daily sales trend
8. 7-day and 30-day moving-average trends
9. Store-versus-product revenue heatmap
10. 3D store revenue chart
11. Top 15 products by revenue
12. Monthly sales growth rate
13. Revenue distribution histogram
14. 3D product revenue chart
15. Revenue share of top stores

## Business Metrics

| Metric | Meaning |
|---|---|
| Total Revenue | Sum of `Sales_Amount` (copied from `Sales_Value`) |
| Total Profit | Estimated profit based on the cost assumption in the notebook |
| Units Sold | Total units sold across the records |
| Average Sale Value | Average `Sales_Amount` per record |
| Profit Margin | Total profit divided by total revenue, multiplied by 100 |
| Monthly Growth | Percentage change in monthly revenue compared with the previous month |

## Important Assumptions & Limitations

- The notebook estimates `Cost_Price` as **70% of `Unit_Price`**. This is an assumption in the code, not a verified cost value from the dataset.
- Profit is calculated as `(Unit_Price - Cost_Price) * Units_Sold`. Confirm that this calculation matches the meaning of your dataset's fields before using the results for business decisions.
- The 30-day forecast repeats the latest 7-day moving average for each of the next 30 days. It is a simple baseline projection, not a trained forecasting model, and it does not account for seasonality, promotions, or other external factors.
- The notebook uses `Sales_Value` as `Sales_Amount`; check the dataset definition to confirm whether this represents transaction revenue.
- The charts and KPI values depend on the supplied dataset and may change when the data changes.

## Output Files

After a successful run, the notebook exports:

- `Monthly_Sales_Report.xlsx`
- `Sales_Forecast_Report.xlsx`

These files are written to the notebook's current working directory.

## Future Improvements

- Add interactive filters and dashboards using Plotly or Streamlit.
- Include category, region, and customer-level analysis if those fields are available.
- Add outlier detection and missing-value handling.
- Compare forecasting methods and evaluate forecast accuracy on historical holdout data.
- Add automated validation for data types, missing values, and duplicate records.

## Author

**Nitish Kumar Verma**

- GitHub: https://github.com/123nitis
- LinkedIn: https://www.linkedin.com/in/nitish-kumar-verma-113136256/

---

If you find this project useful, feel free to star the repository.
