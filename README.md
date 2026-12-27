# Freight rate prediction: expanding-window backtest

A time-ordered model comparison and a reproducible pipeline that prices freight. It predicts a posted dollar rate for each of 12,000 unlabelled November-December loads using labelled January-October data, and prices one fixed Lexington-to-Fort Wayne shipment on every day of December 2025. The benchmark compares Ridge regression, histogram gradient boosting, CatBoost and the direct distance-times-quote estimate.

## How the comparison works

1. Fit on January-April and predict May-June. Expand through June and predict July-August.
2. On each fold, fit each model with all features, all except the quote, and the six scenario fields. Compare with the direct quote baseline on identical loads. Pool absolute dollar error across the two validation blocks.
3. Select the lowest-MAE configuration for the 12,000 loads and the lowest-MAE six-input configuration for the fixed chart. Evaluate those decisions on September-October with training through August.
4. Refit the selected configurations through October. Join final predictions by load ID. The scorer validates the output contracts and generates the chart.

The selection is fixed before the holdout is touched, which is why the numbers below are a test of the selection rule rather than a score chosen afterwards.

## What the backtest found

On 19,367 development loads the best pooled MAEs were $112.46 for Ridge with full features, $112.93 for CatBoost with full features, $113.45 for histogram boosting without the quote, and $306.20 for the direct distance-times-quote estimate. The chart-specific development winner was histogram boosting at $153.11.

On the subsequent 9,523 loads, full-feature Ridge achieved $160.82 MAE, $648.64 RMSE and -$125.11 mean signed error, against $246.02 absolute error for the quote baseline. The chart-specific model achieved $99.41 MAE on that period. The ranking changed across periods, so a single score gives an incomplete view.

## Limitations, stated plainly

- **The model under-predicts and it was not corrected.** Mean signed error on the September-October backtest is -$125.11 per load. The offset only became visible once the holdout was scored, and adding a correction after seeing it would have turned the holdout into part of the fit.
- **Fitted on error per mile, scored on error in dollars.** That weights every load equally per mile, so long loads are under-weighted relative to a dollar-MAE objective.
- **The submitted model was not the best one measured on the holdout.** Two alternatives scored lower on those rows. The selection was fixed on the earlier folds before the holdout was touched, and it was kept rather than switched afterwards.
- Final accuracy on November-December needs the client's own labels, which are not public here.

## Source and licence

This repository is the public overview of the project: description and results. The source code, the assessment inputs and the generated report are private.

All rights reserved. No permission is granted to copy, modify, distribute, sublicense or reuse the project or the material here without prior written permission. See [LICENSE](LICENSE).
