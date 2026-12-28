# What Drives Retail Store Sales?
Multiple regression analysis of 200 retail stores, built in JMP for DS101 at Sacramento State.

## Question
Which marketing and customer engagement measures are associated with monthly store sales, and how should a regional manager prioritize them?

## Model
Monthly sales regressed on six predictors: R² = 0.594, adjusted R² = 0.581, F = 47.02 (p < .0001), RMSE ≈ $75,000.

| Predictor | Associated change in monthly sales | p-value |
|---|---|---|
| Mall location | +$108,500 vs. non-mall | < .0001 |
| Average transaction, per $1 | +$4,370 | < .0001 |
| Email open rate, per point | +$3,630 | < .0001 |
| Loyalty members, per 100 | +$5,100 | .0005 |
| Ad spend, per $1,000 | +$1,140 | .032 |
| Weekly foot traffic | Not significant | .62 |

## Takeaways
- Email engagement and loyalty growth look like the most promising priorities.
- Ad spend and foot traffic are nearly redundant (VIF ≈ 16 and 17), so read their coefficients cautiously. I recommend dropping foot traffic.

## Limitations
The data are observational, so these are associations, not proof of cause. Loyalty membership also appears capped at 8,000.
