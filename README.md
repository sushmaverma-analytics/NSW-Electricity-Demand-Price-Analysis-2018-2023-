# NSW-Electricity-Demand-Price-Analysis-2018-2023-
- An end-to-end data analytics project on AEMO (Australian Energy Market Operator) electricity data for New South Wales, Australia, from raw monthly files to an interactive Power BI dashboard.
- Tools: Python (pandas) · Microsoft Fabric (Lakehouse + Notebook) · Power BI · DAX

#  Project Overview

- Electricity demand and wholesale prices change every few minutes, and prices can swing from negative values to thousands of dollars. This project explores 5+ years of NSW market data to answer:

- How has electricity demand changed from 2018 to 2023?
- Which months and seasons have the highest demand?
- How volatile are prices, and which years stand out?
- What patterns could help a retailer or large consumer manage cost and risk?

# 📂 Dataset

-| Item	|Detail|
-|Source | AEMO Price and Demand data (via Kaggle) |
-|Region |	NSW1 (New South Wales) |
-|Period |January 2018 – June 2023 |
-|Files	65|monthly CSV files (one month missing in the source)|
-|Raw rows|	239,664|
-|Columns	REGION | SETTLEMENTDATE, TOTALDEMAND (MW), RRP ($/MWh), PERIODTYPE |

# Workflow
-|Raw CSVs → Fabric Lakehouse → Python notebook (pandas) → Clean CSV → Power BI dashboard|

# 1. Load
Uploaded 65 monthly CSV files into a Microsoft Fabric Lakehouse
Used os.listdir() to find the files and pd.concat() to combine them into one DataFrame
Checked for missing months by comparing the file names against a full monthly date range
# 2. Inspect
info(), describe(), isnull(), duplicated(), nunique()
Found that REGION and PERIODTYPE had only one value each, so they carried no information
All 239,664 timestamps were unique, so there were no duplicate time slots
# 3. Clean
Converted SETTLEMENTDATE from text to datetime
Dropped single-value columns and renamed columns (demand_mw, price)
Set the datetime as the index for time-series analysis
# 4. Standardise the time grain ⭐ key challenge

- In October 2021 the Australian market moved from 30-minute to 5-minute settlement, so the data contained two different time steps (48 vs 288 rows per day). Mixing them would bias averages and counts toward recent years.

- Used resample("30min").mean() to convert all data to 30-minute intervals, so every year can be compared fairly.

# 5. Handle time gaps
Small gaps (≤ 2 hours) were filled with interpolate(limit=4)
Large gaps (the missing month) were left out rather than filled with invented values
# 6. Outliers
Used the IQR method (Q1 − 1.5×IQR, Q3 + 1.5×IQR) to identify extreme prices
Flagged instead of deleted: in electricity markets, price spikes and negative prices are real market events, not data errors
# 7. Feature engineering

Added year, month, hour, weekday, is_weekend and season (southern-hemisphere seasons) for analysis and dashboard slicers.

# 8. Export

- Saved the clean dataset to the Lakehouse as nsw_clean_30min.csv for Power BI.

# Power BI Dashboard

<img width="1185" height="661" alt="Screenshot 2026-12-13 051922" src="https://github.com/user-attachments/assets/6a528e8d-34a4-478e-ba90-5c20e9664fc0" />


# KPI cards (DAX measures)

# DAX
- Avg Demand (MW)   = AVERAGE(nsw_clean_30min[demand_mw])
- Peak Demand (MW)  = MAX(nsw_clean_30min[demand_mw])
- Avg Price ($/MWh) = AVERAGE(nsw_clean_30min[price])
- Max Price ($/MWh) = MAX(nsw_clean_30min[price])

# Visuals

- Average price by year (column chart)
- Average demand by month (line chart)
- Peak demand by day of month (treemap)
- Max price by quarter (column chart)
- Year-wise summary matrix
- Year range and month slicers
<img width="1042" height="612" alt="Screenshot 2026-12-12 214946" src="https://github.com/user-attachments/assets/950fd504-8ec1-41d4-a153-bc17b2e537f6" />
<img width="956" height="597" alt="Screenshot 2026-12-12 215009" src="https://github.com/user-attachments/assets/34fa267c-fab4-4e4e-9552-1ed07ed1d073" />


#  Key Insights
- |Metric         |Value|
- |Average demand	|7.76K MW |
- |Peak demand    |13.70K MW|
- |Average price	|$98.83/MWh|
- |Maximum price	|$15,100/MWh|
# What I Learned
- Time-series data needs different handling from regular tabular data: consistent time steps, careful gap handling and time-based features.
- In some domains, outliers are the story, not noise.
- Notebook cells must run in order; a clean, reproducible pipeline matters.

#🧭 Business Recommendations
- Retailers: lock in fixed-price contracts before winter to reduce exposure to Q2/winter price spikes.
- Large consumers: shift flexible usage away from peak periods to lower cost.
- Planners: prepare supply for winter peaks, when demand is highest.

# How to Run
- Download the monthly AEMO Price and Demand CSV files for NSW.
- Upload them to a Microsoft Fabric Lakehouse (or a local folder).
- Open notebook/NSW_Electricity_Analysis.ipynb and update the path variable if running locally.
- Run all cells to produce nsw_clean_30min.csv.
- Open the .pbix file in Power BI Desktop, or load the CSV into a new report.

# 👩‍💻 Author

- Sushma Verma, Data Analyst / Business Analyst

🌐 sushmaverma.com 















