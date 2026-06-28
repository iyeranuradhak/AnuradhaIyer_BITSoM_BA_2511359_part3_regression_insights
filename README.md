# Part 3 Regression Insights

## Business problem summary
A retail leadership team wants to understand which store-level factors are associated with monthly sales performance and where management action may improve sales outcomes.

## Dataset description
- Source file: `data/business_regression_data.xlsx`
- Primary sheet reviewed: `store_performance`
- Records: 320
- Columns: 14
- Data dictionary included in the original workbook explains fields such as region, store type, marketing spend, footfall, inventory availability, customer rating, monthly sales, and monthly profit.

## Dependent and independent variables
- **Dependent variable:** `monthly_sales`
- **Potential independent variables:** `marketing_spend`, `footfall`, `avg_discount_pct`, `staff_count`, `inventory_availability_pct`, `competitor_distance_km`, `holiday_flag`, `customer_rating`, `region`, and `store_type`
- **Numerical variables:** marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, monthly_sales, monthly_profit
- **Categorical variables:** `region`, `store_type`, plus `store_id` as an identifier and `month` as a reporting period

## Cleaning and transformation notes
- `month` was converted into a readable monthly date label.
- `avg_discount_pct` is stored as a decimal proportion and may also be interpreted as percentage points.
- `store_type` was converted into dummy variables for regression.
- Missing `customer_rating` values were flagged and imputed with the median for the prepared dataset, though customer rating was not used in the selected final model to avoid over-interpreting partially missing data.
- Variables not useful or risky for this regression: `store_id` as identifier, `monthly_profit` as a secondary outcome/leakage risk, and raw month value unless used carefully as a time/seasonality feature.

## Regression approach
The analysis includes three simple regression models and one multiple regression model:
1. Simple Model 1: monthly sales vs marketing spend
2. Simple Model 2: monthly sales vs footfall
3. Simple Model 3: monthly sales vs inventory availability
4. Multiple Model: monthly sales explained using marketing spend, footfall, discounting, staffing, inventory availability, competitor distance, holiday flag, and store type dummy variables.

## Dummy variable approach
`store_type` was converted into dummy variables. `Residential` is the reference category, so the model includes dummies for Airport, High Street, and Mall stores. This avoids the dummy variable trap caused by including all store type categories together with an intercept.

## Model comparison summary
The final multiple regression model has R-squared = 0.8429, compared with simple model R-squared values of 0.1647 for marketing spend, 0.7363 for footfall, and 0.0148 for inventory availability.

## Final model selected
The selected model is **Multiple Model: Operational + Store Type** because it gives stronger explanatory power and reflects the business reality that sales performance is influenced by more than one operational driver.

## Business recommendation
Leadership should prioritize traffic generation, operational readiness, and store-format-aware decisions. Footfall has the strongest and most consistently useful association with sales in the final model, while marketing spend and store format provide additional context. Discounting and weaker variables should not be over-interpreted without controlled experiments or additional business context.

## Assumptions and limitations
- Regression shows association, not automatic causation.
- The model does not capture local events, competitor promotions, product mix, stockout details, or store-level fixed effects.
- Some predictors may overlap conceptually; for example, staff count and footfall can move together.
- Results should support business prioritization, not replace managerial judgment.

## Screenshots included
- `screenshots/simple_regression_output.png`
- `screenshots/multiple_regression_output.png`
- `screenshots/residuals_preview.png`
- `screenshots/model_comparison_preview.png`
