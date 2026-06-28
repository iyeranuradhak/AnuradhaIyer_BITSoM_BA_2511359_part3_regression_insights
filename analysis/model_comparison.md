# Model Comparison

The table below compares the simple and multiple regression models used to explain monthly sales.

| Model name                               | Dependent variable   | Independent variables                                                                                                                                                                   |   R-squared |   Adjusted R-squared | Significant variables (p < 0.05)                                                                                                                                      | Business usefulness   | Limitations                                                                                                   |
|:-----------------------------------------|:---------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------:|---------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------|:--------------------------------------------------------------------------------------------------------------|
| Simple Model 1: Marketing Spend          | monthly_sales        | marketing_spend                                                                                                                                                                         |      0.1647 |               0.1621 | marketing_spend                                                                                                                                                       | Directional           | Association only; excludes local events, pricing mix, competitor promotions, seasonality beyond holiday flag. |
| Simple Model 2: Footfall                 | monthly_sales        | footfall                                                                                                                                                                                |      0.7363 |               0.7355 | footfall                                                                                                                                                              | Medium                | Association only; excludes local events, pricing mix, competitor promotions, seasonality beyond holiday flag. |
| Simple Model 3: Inventory Availability   | monthly_sales        | inventory_availability_pct                                                                                                                                                              |      0.0148 |               0.0116 | inventory_availability_pct                                                                                                                                            | Directional           | Association only; excludes local events, pricing mix, competitor promotions, seasonality beyond holiday flag. |
| Multiple Model: Operational + Store Type | monthly_sales        | marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, store_type_Airport, store_type_High Street, store_type_Mall |      0.8429 |               0.8377 | marketing_spend, footfall, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, store_type_Airport, store_type_High Street, store_type_Mall | High                  | Association only; excludes local events, pricing mix, competitor promotions, seasonality beyond holiday flag. |

## Interpretation
### Simple Model 1: Marketing Spend
- Variables used: `monthly_sales` as dependent variable; independent variables: marketing_spend.
- R-squared: 0.1647.
- Significant variables: marketing_spend.
- Business usefulness: This model is useful for directional understanding.
- Limitation: It does not prove causality and does not capture all external market/store-level factors.

### Simple Model 2: Footfall
- Variables used: `monthly_sales` as dependent variable; independent variables: footfall.
- R-squared: 0.7363.
- Significant variables: footfall.
- Business usefulness: This model is useful for directional understanding.
- Limitation: It does not prove causality and does not capture all external market/store-level factors.

### Simple Model 3: Inventory Availability
- Variables used: `monthly_sales` as dependent variable; independent variables: inventory_availability_pct.
- R-squared: 0.0148.
- Significant variables: inventory_availability_pct.
- Business usefulness: This model is useful for directional understanding.
- Limitation: It does not prove causality and does not capture all external market/store-level factors.

### Multiple Model: Operational + Store Type
- Variables used: `monthly_sales` as dependent variable; independent variables: marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, store_type_Airport, store_type_High Street, store_type_Mall.
- R-squared: 0.8429.
- Significant variables: marketing_spend, footfall, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, store_type_Airport, store_type_High Street, store_type_Mall.
- Business usefulness: This model is most useful for leadership because it considers multiple sales drivers together.
- Limitation: It does not prove causality and does not capture all external market/store-level factors.

