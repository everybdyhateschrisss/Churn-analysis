# Customer Churn Analysis and Prediction

An end-to-end churn project: a SQL Server ETL pipeline that cleans and loads raw customer data, a Power BI dashboard summarising churn by segment, and a Random Forest classifier that predicts which currently active customers are most likely to churn.

## What it does

- **ETL**: loads raw customer data into a staging table, explores it (gender/contract/state/revenue breakdowns, null checks), then cleans it (default values for missing fields) into a production table
- **Reporting views**: SQL views split customers into joined, churned and stayed segments for dashboarding and modelling
- **Dashboard**: a Power BI report summarising churn by customer segment, with supporting icon assets and summary/prediction screenshots
- **Prediction**: a Random Forest classifier (scikit-learn) trained on the cleaned customer data, predicting which active customers are most likely to churn, then scoring new customers and exporting the flagged accounts for follow-up

## Tech stack

- **SQL Server** (T-SQL): staging, cleaning, views
- **Power BI** for the dashboard
- **Python**: pandas, scikit-learn (`RandomForestClassifier`, `LabelEncoder`, train/test split, feature importance, confusion matrix, classification report)

## Project structure

```
.
├── sql/
│   ├── 01_staging_preview.sql           # Preview of raw staged data
│   ├── 02_exploratory_breakdowns.sql    # Gender/contract/state/revenue breakdowns
│   ├── 03_null_value_check.sql          # Null checks across all staged columns
│   ├── 04_clean_and_load_production.sql # Cleans nulls with defaults, loads prod_Churn
│   └── 05_churn_joined_views.sql        # Views for joined/churned/stayed customers
├── notebooks/
│   └── random_forest_churn_prediction.ipynb   # Model training, evaluation, scoring
├── data/
│   ├── customer_data.csv                # Source customer data
│   └── predict_data.xlsx                # New customers to score
├── dashboard/
│   └── Churn Analysis.pbix              # Power BI churn dashboard
└── assets/
    ├── screenshots/                      # Dashboard summary and prediction screenshots
    └── icons/                            # Icons used in the dashboard
```

## Running it

1. Run the scripts in `sql/` in order against SQL Server to stage, explore, clean and load the data, then build the reporting views.
2. Open `notebooks/random_forest_churn_prediction.ipynb` to train the churn model and score `data/predict_data.xlsx`.
3. Open `dashboard/Churn Analysis.pbix` in Power BI Desktop to view the dashboard.

## Author

Built by [Khutso Sentsho](https://github.com/everybdyhateschrisss) - data engineer and consultant.
