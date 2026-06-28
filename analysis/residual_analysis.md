# Residual Analysis

## Method
For the selected final model, predicted sales were calculated using the multiple regression equation. Residuals were calculated as:

`residual = actual monthly_sales - predicted monthly_sales`

A positive residual means the store-month performed better than the model predicted. A negative residual means the store-month performed below the model prediction.

## Largest positive residuals
| store_id   | month_label   | region   | store_type   |   monthly_sales |   predicted_sales_final_model |   residual_final_model |
|:-----------|:--------------|:---------|:-------------|----------------:|------------------------------:|-----------------------:|
| STR-1030   | 2025-02       | West     | Residential  |          820519 |                        715887 |               104632   |
| STR-1058   | 2025-02       | East     | High Street  |          870937 |                        771964 |                98973.4 |
| STR-1051   | 2025-02       | East     | Airport      |          787716 |                        699798 |                87917.4 |
| STR-1025   | 2025-02       | West     | Mall         |          735509 |                        648506 |                87003.1 |
| STR-1028   | 2025-04       | East     | Mall         |          713611 |                        630239 |                83372   |

## Largest negative residuals
| store_id   | month_label   | region   | store_type   |   monthly_sales |   predicted_sales_final_model |   residual_final_model |
|:-----------|:--------------|:---------|:-------------|----------------:|------------------------------:|-----------------------:|
| STR-1023   | 2025-02       | South    | Mall         |          627172 |                        748052 |              -120880   |
| STR-1017   | 2025-03       | West     | High Street  |          685379 |                        803706 |              -118327   |
| STR-1012   | 2025-01       | West     | Residential  |          595468 |                        707875 |              -112407   |
| STR-1007   | 2025-02       | West     | Mall         |          800452 |                        896101 |               -95649.2 |
| STR-1001   | 2025-04       | East     | Residential  |          658920 |                        754430 |               -95509.7 |

## Business interpretation
The largest positive residuals may indicate store-months where factors not captured in the model helped sales, such as stronger local execution, better product mix, local events, stronger conversion, or more effective promotions. These records are candidates for qualitative review and best-practice mining.

The largest negative residuals may indicate underperformance relative to expected sales. Possible business explanations include local disruptions, poor product assortment, stockouts not fully reflected in the inventory metric, competitor activity, ineffective discounting, or execution issues.

## Under-prediction and over-prediction patterns
The model may under-predict stores that have local strengths not captured by the dataset and over-predict stores where traffic or operational variables look healthy but conversion or product mix is weak. Leadership should use residuals to identify stores for follow-up investigation rather than treating residuals as final proof of good or poor management performance.
