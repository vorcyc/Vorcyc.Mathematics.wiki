Location: [Home](HOME) / [Statistics module](Module_Statistics) / [Time series analysis](Module_Statistics_TimeSeriesAnalysis)

# Statistics module — Statistics Module
## Time series analysis — Time Series Analysis

`Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis` provides time series analysis methods including smoothing, decomposition, forecasting, autocorrelation, partial autocorrelation, moving average, and exponential smoothing. **0.11.0** adds estimated Holt and Holt–Winters models, multiplicative seasons, ARIMA / SARIMA, GARCH, and VAR.

> All methods below are on class: `Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis`

---

:ledger:Contents  
- :bookmark: [Smooth method](#1-smooth-method)  
- :bookmark: [Decompose method](#2-decompose-method)  
- :bookmark: [Forecast method](#3-forecast-method)  
- :bookmark: [Autocorrelation method](#4-autocorrelation-method)  
- :bookmark: [PartialAutocorrelation method](#5-partialautocorrelation-method)  
- :bookmark: [MovingAverage method](#6-movingaverage-method)  
- :bookmark: [ExponentialSmoothing method](#7-exponentialsmoothing-method)  
- :bookmark: [Holt / Holt–Winters (0.10.18)](#8-holt--holt–winters-01018)  
- :bookmark: [Estimated models (0.11.0)](#9-estimated-models-0110)  

---

## Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis class

`Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis` provides time series analysis methods including smoothing, decomposition, forecasting, autocorrelation, partial autocorrelation, moving average, and exponential smoothing. **0.11.0** adds estimated Holt and Holt–Winters models, multiplicative seasons, ARIMA / SARIMA, GARCH, and VAR.

### Methods

#### 1. Smooth method
- `public static T[] Smooth<T>(this Span<T> series, int windowSize) where T : IFloatingPointIeee754<T>`
  - Smooths a time series.
  - Parameters:
    - `series`: Time series data.
    - `windowSize`: Smoothing window size.
  - Returns: Smoothed time series.

#### 2. Decompose method
- `public static (T[] Trend, T[] Seasonal, T[] Residual) Decompose<T>(this Span<T> series, int period) where T : IFloatingPointIeee754<T>`
  - Decomposes a time series into trend, seasonal, and residual components.
  - Parameters:
    - `series`: Time series data.
    - `period`: Seasonal period.
  - Returns: Tuple of trend, seasonal, and residual arrays.

#### 3. Forecast method
- `public static T[] Forecast<T>(this Span<T> series, int forecastPeriod) where T : IFloatingPointIeee754<T>`
  - Forecasts future values of a time series.
  - Parameters:
    - `series`: Time series data.
    - `forecastPeriod`: Number of periods to forecast.
  - Returns: Forecast values array.

#### 4. Autocorrelation method
- `public static T[] Autocorrelation<T>(this Span<T> series, int lagMax) where T : IFloatingPointIeee754<T>`
  - Computes the autocorrelation function of a time series.
  - Parameters:
    - `series`: Time series data.
    - `lagMax`: Maximum lag.
  - Returns: Autocorrelation function values.

#### 5. PartialAutocorrelation method
- `public static T[] PartialAutocorrelation<T>(this Span<T> series, int lagMax) where T : IFloatingPointIeee754<T>`
  - Computes the partial autocorrelation function of a time series.
  - Parameters:
    - `series`: Time series data.
    - `lagMax`: Maximum lag.
  - Returns: Partial autocorrelation function values.

#### 6. MovingAverage method
- `public static T[] MovingAverage<T>(this Span<T> series, int windowSize) where T : IFloatingPointIeee754<T>`
  - Computes the moving average of a time series.
  - Parameters:
    - `series`: Time series data.
    - `windowSize`: Moving average window size.
  - Returns: Moving average values.

#### 7. ExponentialSmoothing method
- `public static T[] ExponentialSmoothing<T>(this Span<T> series, T alpha) where T : IFloatingPointIeee754<T>`
  - Applies exponential smoothing to a time series.
  - Parameters:
    - `series`: Time series data.
    - `alpha`: Smoothing coefficient.
  - Returns: Exponentially smoothed time series.

#### 8. Holt / Holt–Winters (0.10.18)
These live on the same `TimeSeriesAnalysis` partial class (`TimeSeriesAnalysis_Extended.cs`).

- `public static T[] Holt<T>(this ReadOnlySpan<T> series, T alpha, T beta)`
  - Double exponential smoothing fitted values.
- `public static (T[] Fitted, HoltState<T> State) HoltWithState<T>(this ReadOnlySpan<T> series, T alpha, T beta)`
  - Same recurrence, plus the terminal **level** and **trend** (not `fitted[^1] - fitted[^2]`).
- `public static T[] ForecastHolt<T>(this ReadOnlySpan<T> series, int forecastPeriod, T alpha, T beta)`
  - Extrapolates `LastLevel + h · LastTrend`.
- `public static (T[] Fitted, T[] Forecast) HoltWinters<T>(...)`
  - Additive Holt–Winters; forecast uses the last-season vector `S[(h-1) mod m]`.
- `public static (T[] Fitted, T[] Forecast, HoltWintersState<T> State) HoltWintersWithState<T>(...)`
  - Also returns `LastLevel`, `LastTrend`, and `LastSeasonal` so a caller can continue without refitting.

```csharp
var (fitted, state) = series.HoltWithState(0.8, 0.3);
double[] ahead = series.ForecastHolt(5, 0.8, 0.3);
var (hwFit, hwFc, hwState) = series.HoltWintersWithState(12, 6, 0.4, 0.1, 0.2);
```

#### 9. Estimated models (0.11.0)
These types live in `Vorcyc.Mathematics.Statistics`. The smoothing methods above still take caller-supplied weights. The models below choose those weights, or estimate a linear process, and then forecast.

- `public static (T[] Fitted, T[] Forecast) HoltWintersMultiplicative<T>(this ReadOnlySpan<T> series, int seasonLength, int forecastPeriod, T alpha, T beta, T gamma)`
- `public static (T[] Fitted, T[] Forecast, HoltWintersState<T> State) HoltWintersMultiplicativeWithState<T>(...)`
  - Multiplicative Holt–Winters. Needs at least two seasons and a positive series. Fitted values are the filtered `(level + trend) * season` after each update. The forecast is `(L + h T) * S`. `LastSeasonal[0]` is the factor for the next step. Weights are clamped to `[0, 1]`.
- `public static HoltModel<T> HoltModel<T>.Estimate(ReadOnlySpan<T> series)`
  - Searches α and β on a 0.05 grid in `(0, 1)`, then a 0.01 neighborhood, by one-step squared error of the same recurrence as `HoltWithState`. `Forecast(horizon)` is `LastLevel + h * LastTrend`. `HoltModel<T>.OneStepSse` exposes that criterion.
- `public static HoltWintersModel<T> HoltWintersModel<T>.Estimate(ReadOnlySpan<T> series, int seasonLength, HoltWintersSeasonality seasonality = HoltWintersSeasonality.Additive)`
  - Searches α, β, γ on `0.1 … 0.9` by one-step squared error. `HoltWintersSeasonality` is `Additive` or `Multiplicative`. `Forecast` reruns the matching public smoother.
- `public static ArimaModel<T> ArimaModel<T>.Estimate(ReadOnlySpan<T> series, int p, int d, int q, int seasonLength = 1, int seasonalP = 0, int seasonalD = 0, int seasonalQ = 0, bool? includeConstant = null)`
  - ARIMA / SARIMA on the differenced series, in regression form `w_t = c + Σ φ w_{t-k} + Σ θ e_{t-k} + e_t`. An AR(1) stores `φ`, not `−φ`. A constant is included when both difference orders are zero, unless `includeConstant` says otherwise. A seasonal order needs `seasonLength > 1`; an unused season length is stored as 1. When a nonseasonal order and a seasonal order are both positive, the product lags are estimated too. Pure AR is least squares; MA uses Hannan–Rissanen. `Forecast` sets future innovations to zero and integrates the stored tails. `Residuals` line up with the original series (leading warmup zeros).
- `public static GarchModel<T> GarchModel<T>.Estimate(ReadOnlySpan<T> series, int garchOrder = 1, int archOrder = 1)`
  - Gaussian GARCH on a demeaned series, at least 30 samples. `garchOrder` counts lagged variances and `archOrder` counts lagged squared innovations. The intercept uses variance targeting. Parameters stay in `[0, 0.999)` and persistence stays below `0.999`. `ForecastVariance(horizon)` uses `E[ε²] = σ²` for future steps.
- `public static VarModel<T> VarModel<T>.Estimate(T[,] series, int order, bool includeConstant = true)`
  - Vector autoregression, rows = time and columns = variables. Each equation is least squares. `Coefficients[lag]` maps lagged variables (columns) into equations (rows). `Forecast(horizon)` returns a time-by-variable matrix from the last `order` rows. The panel must be longer than `order + dimension`.

```csharp
using Vorcyc.Mathematics.Statistics;

var holt = HoltModel<double>.Estimate(series);
double[] ahead = holt.Forecast(5);

var seasonal = series.HoltWintersMultiplicative(seasonLength: 12, forecastPeriod: 6, alpha: 0.4, beta: 0.1, gamma: 0.2);

var arima = ArimaModel<double>.Estimate(series, p: 1, d: 0, q: 0);
double[] arAhead = arima.Forecast(8);

var garch = GarchModel<double>.Estimate(returns);
double[] variance = garch.ForecastVariance(5);

var varModel = VarModel<double>.Estimate(panel, order: 1);
double[,] panelAhead = varModel.Forecast(4);
```

### Code example
Example using multiple methods from the `TimeSeriesAnalysis` class, with comments:

```csharp
using System;
using Vorcyc.Mathematics.Statistics;

public class TimeSeriesAnalysisExample
{
    public static void Main()
    {
        // Define time series data
        Span<double> series = new double[] { 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0 };

        // Smooth
        double[] smoothedSeries = series.Smooth(3);
        Console.WriteLine("Smoothed Series: " + string.Join(", ", smoothedSeries));

        // Decompose
        var (trend, seasonal, residual) = series.Decompose(3);
        Console.WriteLine("Trend: " + string.Join(", ", trend));
        Console.WriteLine("Seasonal: " + string.Join(", ", seasonal));
        Console.WriteLine("Residual: " + string.Join(", ", residual));

        // Forecast
        double[] forecast = series.Forecast(5);
        Console.WriteLine("Forecast: " + string.Join(", ", forecast));

        // Autocorrelation
        double[] acf = series.Autocorrelation(5);
        Console.WriteLine("Autocorrelation: " + string.Join(", ", acf));

        // Partial autocorrelation
        double[] pacf = series.PartialAutocorrelation(5);
        Console.WriteLine("Partial Autocorrelation: " + string.Join(", ", pacf));

        // Moving average
        double[] movingAverage = series.MovingAverage(3);
        Console.WriteLine("Moving Average: " + string.Join(", ", movingAverage));

        // Exponential smoothing
        double[] exponentialSmoothing = series.ExponentialSmoothing(0.5);
        Console.WriteLine("Exponential Smoothing: " + string.Join(", ", exponentialSmoothing));
    }
}
```


