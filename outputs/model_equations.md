# Model Equations

## Simple regression equations
### Simple Model 1: Marketing Spend
- Equation: `monthly_sales = 561,538.79 + 2.1219×marketing_spend`
- R-squared: 0.1647
- Coefficient for `marketing_spend`: 2.1219; p-value: <0.001.
- Business meaning: for each one-unit increase in `marketing_spend`, monthly sales are expected to change by 2.12, holding nothing else constant because this is a simple one-variable model.
- Usefulness: Useful based on p-value and explanatory power.

### Simple Model 2: Footfall
- Equation: `monthly_sales = 445,963.54 + 35.7531×footfall`
- R-squared: 0.7363
- Coefficient for `footfall`: 35.7531; p-value: <0.001.
- Business meaning: for each one-unit increase in `footfall`, monthly sales are expected to change by 35.75, holding nothing else constant because this is a simple one-variable model.
- Usefulness: Useful based on p-value and explanatory power.

### Simple Model 3: Inventory Availability
- Equation: `monthly_sales = 469,743.16 + 2,398.0718×inventory_availability_pct`
- R-squared: 0.0148
- Coefficient for `inventory_availability_pct`: 2,398.0718; p-value: 0.0311.
- Business meaning: for each one-unit increase in `inventory_availability_pct`, monthly sales are expected to change by 2,398.07, holding nothing else constant because this is a simple one-variable model.
- Usefulness: Useful based on p-value and explanatory power.


## Multiple regression equation
`monthly_sales = 107,699.44 + 1.1739×marketing_spend + 27.1256×footfall - 53,555.9718×avg_discount_pct + 3,414.2662×staff_count + 3,093.8332×inventory_availability_pct - 3,141.4901×competitor_distance_km + 14,489.5885×holiday_flag + 40,753.3212×store_type_Airport + 17,813.5669×store_type_High Street + 31,662.1256×store_type_Mall`

## Coefficient explanation
- Intercept: 107,699.44. This is the model baseline when numerical predictors are zero and the store type is Residential. It is mainly a mathematical anchor, not a realistic business scenario.
- `marketing_spend`: 1.17. A one-unit increase is associated with a 1.17 change in monthly sales, holding other variables constant. p-value: <0.001.
- `footfall`: 27.13. A one-unit increase is associated with a 27.13 change in monthly sales, holding other variables constant. p-value: <0.001.
- `avg_discount_pct`: -53,555.97. A one-unit increase is associated with a -53,555.97 change in monthly sales, holding other variables constant. p-value: 0.1309.
- `staff_count`: 3,414.27. A one-unit increase is associated with a 3,414.27 change in monthly sales, holding other variables constant. p-value: 0.0058.
- `inventory_availability_pct`: 3,093.83. A one-unit increase is associated with a 3,093.83 change in monthly sales, holding other variables constant. p-value: <0.001.
- `competitor_distance_km`: -3,141.49. A one-unit increase is associated with a -3,141.49 change in monthly sales, holding other variables constant. p-value: <0.001.
- `holiday_flag`: 14,489.59. A one-unit increase is associated with a 14,489.59 change in monthly sales, holding other variables constant. p-value: 0.0240.
- `store_type_Airport`: 40,753.32. Compared with Residential stores, this store type is associated with a sales difference of 40,753.32, after controlling for other variables. p-value: <0.001.
- `store_type_High Street`: 17,813.57. Compared with Residential stores, this store type is associated with a sales difference of 17,813.57, after controlling for other variables. p-value: 0.0025.
- `store_type_Mall`: 31,662.13. Compared with Residential stores, this store type is associated with a sales difference of 31,662.13, after controlling for other variables. p-value: <0.001.

## Dummy variable explanation
The categorical variable `store_type` was converted into dummy variables. The model uses:
- `store_type_Airport`
- `store_type_High Street`
- `store_type_Mall`

The reference category is **Residential**. Residential is not included as a separate dummy because including all categories together with an intercept would create redundancy. Each store-type coefficient should therefore be read as the estimated difference versus Residential stores, after controlling for the other variables in the model.

## Final model selected
The selected final model is **Multiple Model: Operational + Store Type**.

## Reason for selecting the final model
It has the highest explanatory power among the models tested and is more business-realistic because it considers multiple drivers at the same time. It helps leadership evaluate traffic, marketing, discounting, operational readiness, competitive context, holiday effect, and store format together rather than over-relying on a single driver.
