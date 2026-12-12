# Data

The project uses real business data from **Al Madar Medical Company** (Jan 2021 – Dec 2024). It includes customer names, prices and order details, so **the data files are not published in this repository**.

## Expected layout

If you have access to the data, place the files like this:

```
data/
├── raw/
│   └── al_madar_raw_data.xlsx              # Original 4 sheets: SALES, STOCK, PIPELINE, OPEN POs
├── interim/
│   ├── cleaned_analysis.xlsx               # Output of notebooks/01_data_cleaning_and_eda.ipynb
│   └── cleaned_data_before_kpis.xlsx       # Cleaned, renamed columns, before KPI calculation
├── processed/
│   ├── final_normalized_data.xlsx          # Normalized tables: sales, products, customers, suppliers, pipeline, open_pos, warehouse
│   ├── firestore_export.xlsx               # Export of the app's Firestore collections, incl. forecasts and Business_Rules
│   └── column_mapping.xlsx                 # Final column names per table
└── sku_selection/
    ├── best_skus_for_forecasting.xlsx      # First-phase SKU metrics (volume, revenue, CV)
    ├── expanded_skus_summary.xlsx
    ├── categorized_51_skus_analysis.xlsx   # 51 shortlisted SKUs: business unit, demand, ABC category
    ├── filtered_datasets_51_skus.xlsx      # All 4 sheets filtered to the 51 SKUs
    ├── forecastable_skus_categorization.xlsx  # Category of the 312 forecastable SKUs
    ├── stock_quantity_ranges.xlsx          # Stock split into quantity bands
    └── common_stock_sales_quantity_ranges.xlsx
```

## Source sheets

| Sheet | Rows | Key columns |
|---|---|---|
| SALES | 32,428 | `INVOICE #`, `INVOICE DATE`, `ARTICLE #`, `QUANTITY`, `UNIT PRICE`, `SALES AMOUNT 1`, `CUSTOMER`, `REGION`, `SECTOR`, `SUPPLIER`, `BUISNESS UNIT`, `CATEGORY`, `LINE` |
| STOCK | 1,086 | `ARTICLE #`, `QUANTITY`, `UOM`, `UNIT PRICE`, `TOTAL AMOUNT`, `SUPPLIER`, `BUSINESS UNIT`, `LINE` |
| PIPELINE | 792 | `Code`, `Qnty`, `U/P SAR`, `T.Amount`, `ORDER DATE`, `ORDER #`, `SUPPLIER2` |
| OPEN POs | 3,411 | `CUSTOMER`, `SO #`, `ARTICLE #`, `U.P`, `QTY BALANCE`, `AMT BALANCE`, `SECTOR`, `REGION` |
