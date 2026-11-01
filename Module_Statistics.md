Location: [Home](HOME) / [Statistics module](Module_Statistics)

# Statistics module — Statistics Module

The `Vorcyc.Mathematics.Statistics` namespace provides comprehensive statistical analysis tools, including basic and advanced statistics, probability distributions, sequence comparison and search, covariance and correlation, extreme value finding, numeric extension methods, and time series analysis.

> **0.10.18**: Holt / Holt–Winters expose terminal state (`HoltWithState` / `HoltWintersWithState`); `ForecastHolt` uses the last level+trend. **0.11.0** adds `HoltModel<T>`, multiplicative Holt–Winters, `HoltWintersModel<T>`, `ArimaModel<T>`, `GarchModel<T>`, and `VarModel<T>`. See [Time series analysis](Module_Statistics_TimeSeriesAnalysis#9-estimated-models-0110).

> Root namespace for all types in this module: `Vorcyc.Mathematics.Statistics`

:ledger:Contents  
- :bookmark: [Basic statistics functions](Module_Statistics_Basic)
- :bookmark: [Advanced statistics functions](Module_Statistics_Advanced)
- :bookmark: [Other statistics functions](Module_Statistics_Others)
- :bookmark: [Distribution functions](Module_Statistics_Distribution)
- :bookmark: [Time series analysis](Module_Statistics_TimeSeriesAnalysis)
- :bookmark: [IComparable extensions](Module_Statistics_IComparableExtension)
- :bookmark: [ExtremeValueFinder](Module_Statistics_ExtremeValueFinder)
- :bookmark: [INumber extensions](Module_Statistics_INumberExtension)


---

- `Vorcyc.Mathematics.Statistics.Basic`: Basic statistics including mean, median, mode, variance, standard deviation, and coefficient of variation.
- `Vorcyc.Mathematics.Statistics.Advanced`: Advanced statistics including percentiles, quartiles, skewness, kurtosis, confidence intervals, hypothesis tests, ANOVA, chi-square tests, and nonparametric tests.
- `Vorcyc.Mathematics.Statistics.Distribution`: Probability distributions including normal, Poisson, exponential, binomial, multinomial, Gamma, and Beta.
- `Vorcyc.Mathematics.Statistics.IComparableExtension`: Extension methods to compare and find min/max in sequences, with parallel support.
- `Vorcyc.Mathematics.Statistics.Others`: Other statistics such as covariance, correlation, and simple linear regression.
- `Vorcyc.Mathematics.Statistics.ExtremeValueFinder`: Methods to find max and min values in sequences.
- `Vorcyc.Mathematics.Statistics.INumberExtension`: Numeric extension methods with SIMD optimization, including max/min search in spans.
- `Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis`: Time series methods including smoothing, decomposition, forecasting, autocorrelation, partial autocorrelation, moving average, and exponential smoothing, plus estimated Holt / Holt–Winters, ARIMA, GARCH, and VAR (0.11.0).

