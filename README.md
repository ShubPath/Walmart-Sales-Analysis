# Walmart Sales Analysis

Analysis of 6,435 weekly sales records from 45 Walmart stores
(February 2010 to October 2012), using Python, SQL and Power BI.

![Dashboard](dashboard/Walmart_Sales_Dashboard.jpg)

## Questions
1. Do holiday weeks sell more than normal weeks?
2. Which stores perform best and worst?
3. How do sales change over time?

## Key findings
- **Holidays:** holiday weeks average about 7.8% higher sales
  ($1.12M vs $1.04M per store per week).
- **Stores:** the top five by average weekly sales are 20, 4, 14, 13 and 2.
  Store 20 averages about 8 times as much as the lowest, Store 33.
- **Seasonality:** sales surge around Thanksgiving and Christmas,
  then drop sharply.

## Recommendations
- Plan stock and staffing early for late November and December.
- Investigate what separates the strongest and weakest stores.

## Process
1. Checked for missing values and duplicates, and converted dates (Python).
2. Explored holiday, store and time patterns (pandas, matplotlib).
3. Verified store rankings and ranked stores by year (SQLite).
4. Built a dashboard (Power BI).

## Project structure
```
├── data/         raw and cleaned CSV files
├── notebooks/    01_explore.ipynb, 02_sql.ipynb
└── dashboard/    Power BI file and screenshot
```

## How to run
1. Install the libraries: `pip install pandas matplotlib ipykernel`
2. Run `notebooks/01_explore.ipynb`, then `notebooks/02_sql.ipynb`.

## Limitations
- Less than three full years of data.
- No information on store size, location or products.
- The week before Christmas is mostly not flagged as a holiday.
- Economic factors (CPI, unemployment, fuel price) were not analysed.

## Data source
Walmart weekly sales dataset: [add the link you downloaded it from]