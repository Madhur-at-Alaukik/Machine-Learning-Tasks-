# Machine Learning – Daily Task Update
## Day 34: Time-Series Analysis and Forecasting

A time series is a sequence of measurements indexed by time. Forecasting predicts future values using information that would have been available at the forecast origin.

### 1. Trend, Seasonality and Residuals

- **Trend** is a long-term increase or decrease.
- **Seasonality** is a pattern that repeats at a known interval, such as day of week or month of year.
- **Residuals** are what remains after the modeled pattern and forecast are removed.

Plot the series, check missing timestamps and identify the prediction horizon. **Stationarity** roughly means the statistical properties of a series do not change over time; some forecasting methods rely on this assumption or transformations to approximate it.

### 2. Time-Aware Features and Splits

A **lag feature** uses a past value, for example demand yesterday. A rolling statistic summarizes a past window. Build such features using only earlier observations; shifting before rolling prevents the current target from entering its own feature.

~~~python
df = df.sort_values("date").copy()
df["lag_1"] = df["demand"].shift(1)
df["rolling_mean_7"] = df["demand"].shift(1).rolling(7).mean()
df = df.dropna(subset=["lag_1", "rolling_mean_7"])

cutoff = int(len(df) * 0.80)
train_df = df.iloc[:cutoff]
test_df = df.iloc[cutoff:]
~~~

Keep chronological order for train, validation and test. If the business makes forecasts repeatedly, use rolling-origin validation to simulate those forecast dates.

### 3. Baselines, ARIMA and Metrics

A **naive baseline** may predict the last observed value. Seasonal naive forecasts repeat the value from the same season last period. Compare more complex models with a baseline.

ARIMA models use autoregressive terms, differencing and moving-average errors. SARIMA adds seasonal terms. These are model families with assumptions and settings that must be validated on the correct time horizon.

MAE and RMSE measure forecast errors in target units. MAPE divides by actual values, so it can become undefined or extreme when actual values are zero or close to zero. Consider alternatives such as MAE or a scaled error metric.

### Practice task

Load a time-indexed dataset, parse and sort timestamps, visualize trend and seasonality, create lag or rolling features, and compare a forecast with a naive baseline on a later period. Report MAE or RMSE and explain why random shuffling would be inappropriate.

**Practical objective:** Build a time-aware forecast evaluation and avoid features that use future information.

**Further reading**
- [Time-related feature engineering](https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html)
- [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
