# Power BI Desktop: build and verify the report
Import CSV files from `powerbi/` using Get Data > Text/CSV. Set dates to Date, financial fields to Decimal number, counts to Whole number. Set Row ID to Whole number; never sum it. Use separate tables for history and test predictions; avoid automatic relationships and many-to-many joins. Keep slicers page-local. Model metrics and importance are separate independent tables. No raw customer names are exported.

## Page 1: Historical retail performance
Use historical_actuals only. Cards: Total Sales, Total Profit, Total Orders, Total Quantity, Profit Margin. Add category/region/segment bars and order-date monthly trend. Slicers: year, region, category, segment. Example DAX measures (table names must match imports):
```
Total Sales = SUM(historical_actuals[Sales])
Total Profit = SUM(historical_actuals[Profit])
Total Orders = DISTINCTCOUNT(historical_actuals[Order Key])
Total Quantity = SUM(historical_actuals[Quantity])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Historical Loss Lines = SUM(historical_actuals[Loss Indicator])
```
## Page 2: Held-out predictive profitability (2026 only)
Use test_predictions only. Cards and charts: actual profit, predicted profit, MAE, RMSE, actual/predicted loss lines, scatter actual vs predicted (Row ID as detail), profit by category, residuals. Slicers: region, category, segment, month. Do not label predictions as live forecasts. Set scatter to one dot per Row ID. Use these DAX measures:
```
Actual Test Profit = SUM(test_predictions[Actual_Profit])
Predicted Test Profit = SUM(test_predictions[Predicted_Profit])
Test MAE = AVERAGE(test_predictions[Absolute_Error])
Test RMSE = SQRT(AVERAGE(test_predictions[Squared_Error]))
Actual Loss Lines = SUM(test_predictions[Actual_Loss])
Predicted Loss Lines = SUM(test_predictions[Predicted_Loss])
Test Lines = COUNTROWS(test_predictions)
```
## Page 3: Model evaluation
Use model_metrics (one row per model), validation_metrics, quarterly_metrics and feature_importance independently. Show all four test MAE/RMSE/R2 values and validation winner flag. Do not sum R2 or combine model metrics across models. Add permutation-importance bar chart. Display a note: model chosen using validation only. No user study was conducted.

## Verification
Compare cards and filtered scenarios against dashboard_reconciliation_expected.csv. Check count equality and numerical differences using a tolerance of 0.01 in displayed units (account for rounding). Record actual observed values, pass/fail and evidence filenames. Complete dashboard_manual_tests.csv, capture screenshots and save the functional .pbix. This cannot be automatically completed from Colab. Do not mark Power BI tests passed until actually performed. No inference of managerial effectiveness is warranted.
