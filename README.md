# Time-Series Forecasting & Machine Learning in R

**UNT DSCI 5340, Predictive Analytics & Business Forecasting (Summer 2025)**

## 1. Canadian gas production: time-series analysis ([notebook](notebooks/time_series_canadian_gas.Rmd) · [report](reports/time_series_canadian_gas.pdf))
- Explored monthly production with `autoplot`, `gg_season` and `gg_subseries` (fpp3 / tsibble)
- Tested a **Box-Cox** transformation (Guerrero lambda) and explained why it fails to stabilize variance here
- Analyzed seasonality changes across decades and decomposed trend and seasonal components (STL)

## 2. Boston housing: KNN regression ([notebook](notebooks/knn_regression_boston.Rmd) · [report](reports/knn_regression_boston.pdf))
- 75/25 stratified train/test split with `caret::createDataPartition`
- Centered and scaled features fit on training data only (no leakage)
- Tuned *k* = 1–15 with **5-fold cross-validation**, then compared RMSE vs *k* and scored on the test set

## Tools
R · fpp3 · tsibble · feasts · caret · MASS · ggplot2 · R Markdown
