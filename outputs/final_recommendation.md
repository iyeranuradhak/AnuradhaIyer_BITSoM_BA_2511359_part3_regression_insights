# Final Recommendation

## Executive summary
The regression evidence suggests that monthly sales are most strongly associated with store traffic and a combination of operational and store-format factors. The final multiple regression model explains a materially higher share of variation in monthly sales than the simple models, with R-squared of 0.8429.

## Factors most strongly associated with monthly sales
Significant or practically important factors in the final model include:
- `marketing_spend`: coefficient 1.17, p-value <0.001
- `footfall`: coefficient 27.13, p-value <0.001
- `staff_count`: coefficient 3,414.27, p-value 0.0058
- `inventory_availability_pct`: coefficient 3,093.83, p-value <0.001
- `competitor_distance_km`: coefficient -3,141.49, p-value <0.001
- `holiday_flag`: coefficient 14,489.59, p-value 0.0240
- `store_type_Airport`: coefficient 40,753.32, p-value <0.001
- `store_type_High Street`: coefficient 17,813.57, p-value 0.0025
- `store_type_Mall`: coefficient 31,662.13, p-value <0.001

Footfall is the clearest business driver because it directly reflects customer traffic. Store type and operational variables add context, but should be interpreted alongside store realities rather than in isolation.

## Variables leadership should focus on
1. **Footfall and traffic generation:** Improve campaigns, local partnerships, store visibility, and customer acquisition actions that bring more shoppers into stores.
2. **Inventory availability:** Maintain product availability so traffic can convert into sales.
3. **Marketing spend effectiveness:** Treat marketing spend as an investment to optimize, not simply a budget to increase. Track whether additional spend produces incremental footfall and conversion.
4. **Store-type strategy:** Compare formats such as Airport, High Street, Mall, and Residential stores using the dummy-variable insights, while recognizing that each format has different economics.

## Variables that should not be over-interpreted
Variables with weaker statistical evidence or difficult interpretation in the final model include:
- `avg_discount_pct`: p-value 0.1309

These variables may still matter operationally, but this dataset/model does not provide strong enough evidence to make them standalone leadership levers.

## Recommended business action
Use the final model as a prioritization tool. Focus on actions that increase qualified footfall and protect product availability, then review stores with large positive residuals to identify local best practices and stores with large negative residuals to diagnose execution gaps.

## Risks and limitations
- The model does not include product mix, pricing architecture, competitor promotions, local events, store size, weather, or store manager execution.
- Some predictors can be related to each other, such as staff count and footfall, which can make individual coefficients harder to interpret.
- Dummy variables show differences relative to Residential stores, not universal superiority of one store format.
- Residuals highlight investigation opportunities, not proof of good or poor performance.

## Why association is not causation
Regression identifies statistical associations after controlling for included variables. It does not automatically prove that changing one variable will cause sales to change by the coefficient amount. For causation, leadership would need stronger evidence such as controlled experiments, phased pilots, matched-store comparisons, or causal impact analysis.
