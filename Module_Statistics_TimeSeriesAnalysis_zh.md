当前位置 : [首页](HOME_zh)/[统计模块](Module_Statistics_zh)/[时间序列分析](Module_Statistics_TimeSeriesAnalysis_zh)

# 统计模块 - Statistics Module
## 时间序列分析 - Time Series Analysis

`Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis` 是一个提供时间序列分析方法的类，包括平滑、分解、预测、自相关、偏自相关、移动平均和指数平滑。**0.11.0** 增加会估计系数的 Holt / Holt–Winters、乘法季节项、ARIMA / SARIMA、GARCH 和 VAR。

> 以下方法均位于类 ：Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis

---

:ledger:目录  
- :bookmark: [Smooth 方法](#1-smooth-方法)  
- :bookmark: [Decompose 方法](#2-decompose-方法)  
- :bookmark: [Forecast 方法](#3-forecast-方法)  
- :bookmark: [Autocorrelation 方法](#4-autocorrelation-方法)  
- :bookmark: [PartialAutocorrelation 方法](#5-partialautocorrelation-方法)  
- :bookmark: [MovingAverage 方法](#6-movingaverage-方法)  
- :bookmark: [ExponentialSmoothing 方法](#7-exponentialsmoothing-方法)  
- :bookmark: [Holt / Holt–Winters（0.10.18）](#8-holt--holt–winters01018)  
- :bookmark: [估计后的模型（0.11.0）](#9-估计后的模型0110)  

---

## Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis 类

Vorcyc.Mathematics.Statistics.TimeSeriesAnalysis 是一个提供时间序列分析方法的类，包括平滑、分解、预测、自相关、偏自相关、移动平均和指数平滑。**0.11.0** 增加会估计系数的 Holt / Holt–Winters、乘法季节项、ARIMA / SARIMA、GARCH 和 VAR。

### 方法

#### 1. Smooth 方法
- `public static T[] Smooth<T>(this Span<T> series, int windowSize) where T : IFloatingPointIeee754<T>`
  - 实现时间序列的平滑。
  - 参数:
    - `series`: 时间序列数据。
    - `windowSize`: 平滑窗口的大小。
  - 返回值: 平滑后的时间序列。

#### 2. Decompose 方法
- `public static (T[] Trend, T[] Seasonal, T[] Residual) Decompose<T>(this Span<T> series, int period) where T : IFloatingPointIeee754<T>`
  - 实现时间序列的分解，返回趋势、季节性和残差。
  - 参数:
    - `series`: 时间序列数据。
    - `period`: 季节周期。
  - 返回值: 包含趋势、季节性和残差的元组。

#### 3. Forecast 方法
- `public static T[] Forecast<T>(this Span<T> series, int forecastPeriod) where T : IFloatingPointIeee754<T>`
  - 实现时间序列的预测，返回预测值。
  - 参数:
    - `series`: 时间序列数据。
    - `forecastPeriod`: 预测期数。
  - 返回值: 预测值数组。

#### 4. Autocorrelation 方法
- `public static T[] Autocorrelation<T>(this Span<T> series, int lagMax) where T : IFloatingPointIeee754<T>`
  - 计算时间序列的自相关函数。
  - 参数:
    - `series`: 时间序列数据。
    - `lagMax`: 最大滞后期数。
  - 返回值: 自相关函数值数组。

#### 5. PartialAutocorrelation 方法
- `public static T[] PartialAutocorrelation<T>(this Span<T> series, int lagMax) where T : IFloatingPointIeee754<T>`
  - 计算时间序列的偏自相关函数。
  - 参数:
    - `series`: 时间序列数据。
    - `lagMax`: 最大滞后期数。
  - 返回值: 偏自相关函数值数组。

#### 6. MovingAverage 方法
- `public static T[] MovingAverage<T>(this Span<T> series, int windowSize) where T : IFloatingPointIeee754<T>`
  - 计算时间序列的移动平均。
  - 参数:
    - `series`: 时间序列数据。
    - `windowSize`: 移动平均窗口的大小。
  - 返回值: 移动平均值数组。

#### 7. ExponentialSmoothing 方法
- `public static T[] ExponentialSmoothing<T>(this Span<T> series, T alpha) where T : IFloatingPointIeee754<T>`
  - 实现时间序列的指数平滑。
  - 参数:
    - `series`: 时间序列数据。
    - `alpha`: 平滑系数。
  - 返回值: 指数平滑后的时间序列。

#### 8. Holt / Holt–Winters（0.10.18）
这些方法在同一个 `TimeSeriesAnalysis` 分部类（`TimeSeriesAnalysis_Extended.cs`）。

- `public static T[] Holt<T>(this ReadOnlySpan<T> series, T alpha, T beta)`
  - 二次指数平滑的拟合值。
- `public static (T[] Fitted, HoltState<T> State) HoltWithState<T>(this ReadOnlySpan<T> series, T alpha, T beta)`
  - 同一递推，另返回末 **level** 与 **trend**（不是 `fitted[^1] - fitted[^2]`）。
- `public static T[] ForecastHolt<T>(this ReadOnlySpan<T> series, int forecastPeriod, T alpha, T beta)`
  - 按 `LastLevel + h · LastTrend` 外推。
- `public static (T[] Fitted, T[] Forecast) HoltWinters<T>(...)`
  - 加法 Holt–Winters；预报使用末季向量 `S[(h-1) mod m]`。
- `public static (T[] Fitted, T[] Forecast, HoltWintersState<T> State) HoltWintersWithState<T>(...)`
  - 同时返回 `LastLevel`、`LastTrend`、`LastSeasonal`，便于不重新拟合地继续预报。

```csharp
var (fitted, state) = series.HoltWithState(0.8, 0.3);
double[] ahead = series.ForecastHolt(5, 0.8, 0.3);
var (hwFit, hwFc, hwState) = series.HoltWintersWithState(12, 6, 0.4, 0.1, 0.2);
```

#### 9. 估计后的模型（0.11.0）
这些类型位于 `Vorcyc.Mathematics.Statistics`。上面的平滑方法仍由调用方给出系数。下面的模型会选出这些系数，或估计一个线性过程，然后再预报。

- `public static (T[] Fitted, T[] Forecast) HoltWintersMultiplicative<T>(this ReadOnlySpan<T> series, int seasonLength, int forecastPeriod, T alpha, T beta, T gamma)`
- `public static (T[] Fitted, T[] Forecast, HoltWintersState<T> State) HoltWintersMultiplicativeWithState<T>(...)`
  - 乘法 Holt–Winters。至少两个季节，序列应为正。拟合值是每次更新后的 `(level + trend) * season`。预报是 `(L + h T) * S`。`LastSeasonal[0]` 是下一步的季节因子。权重被限制在 `[0, 1]`。
- `public static HoltModel<T> HoltModel<T>.Estimate(ReadOnlySpan<T> series)`
  - 在 `(0, 1)` 上以 0.05 搜索 α、β，再在邻域以 0.01 细化，准则是与 `HoltWithState` 相同递推的一步平方误差。`Forecast(horizon)` 是 `LastLevel + h * LastTrend`。`HoltModel<T>.OneStepSse` 公开这个准则。
- `public static HoltWintersModel<T> HoltWintersModel<T>.Estimate(ReadOnlySpan<T> series, int seasonLength, HoltWintersSeasonality seasonality = HoltWintersSeasonality.Additive)`
  - 在 `0.1 … 0.9` 上搜索 α、β、γ，准则是一步平方误差。`HoltWintersSeasonality` 为 `Additive` 或 `Multiplicative`。`Forecast` 再调用对应的公开平滑方法。
- `public static ArimaModel<T> ArimaModel<T>.Estimate(ReadOnlySpan<T> series, int p, int d, int q, int seasonLength = 1, int seasonalP = 0, int seasonalD = 0, int seasonalQ = 0, bool? includeConstant = null)`
  - 差分序列上的 ARIMA / SARIMA，回归形式 `w_t = c + Σ φ w_{t-k} + Σ θ e_{t-k} + e_t`。AR(1) 存的是 `φ`，不是 `−φ`。两个差分阶都是 0 时默认带常数，除非 `includeConstant` 另行指定。季节阶要求 `seasonLength > 1`；不用季节时存成 1。非季节阶和季节阶同时为正时，乘积滞后也一起估计。纯 AR 用最小二乘，MA 用 Hannan–Rissanen。`Forecast` 把未来新息置零，并用保存的尾部做积分。`Residuals` 与原序列对齐（开头预热为零）。
- `public static GarchModel<T> GarchModel<T>.Estimate(ReadOnlySpan<T> series, int garchOrder = 1, int archOrder = 1)`
  - 去均值序列上的高斯 GARCH，至少 30 个样本。`garchOrder` 是方差滞后个数，`archOrder` 是平方新息滞后个数。截距用方差定向。参数留在 `[0, 0.999)`，持续性低于 `0.999`。`ForecastVariance(horizon)` 对未来步使用 `E[ε²] = σ²`。
- `public static VarModel<T> VarModel<T>.Estimate(T[,] series, int order, bool includeConstant = true)`
  - 向量自回归。行是时间，列是变量。每个方程单独做最小二乘。`Coefficients[lag]` 把滞后变量（列）映到方程（行）。`Forecast(horizon)` 从最后 `order` 行出发，返回时间×变量矩阵。样本长度要大于 `order + 变量数`。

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

### 代码示例
以下是一个使用 TimeSeriesAnalysis 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.Statistics;

public class TimeSeriesAnalysisExample
{
    public static void Main()
    {
        // 定义时间序列数据
        Span<double> series = new double[] { 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0 };

        // 平滑
        double[] smoothedSeries = series.Smooth(3);
        Console.WriteLine("Smoothed Series: " + string.Join(", ", smoothedSeries));

        // 分解
        var (trend, seasonal, residual) = series.Decompose(3);
        Console.WriteLine("Trend: " + string.Join(", ", trend));
        Console.WriteLine("Seasonal: " + string.Join(", ", seasonal));
        Console.WriteLine("Residual: " + string.Join(", ", residual));

        // 预测
        double[] forecast = series.Forecast(5);
        Console.WriteLine("Forecast: " + string.Join(", ", forecast));

        // 自相关函数
        double[] acf = series.Autocorrelation(5);
        Console.WriteLine("Autocorrelation: " + string.Join(", ", acf));

        // 偏自相关函数
        double[] pacf = series.PartialAutocorrelation(5);
        Console.WriteLine("Partial Autocorrelation: " + string.Join(", ", pacf));

        // 移动平均
        double[] movingAverage = series.MovingAverage(3);
        Console.WriteLine("Moving Average: " + string.Join(", ", movingAverage));

        // 指数平滑
        double[] exponentialSmoothing = series.ExponentialSmoothing(0.5);
        Console.WriteLine("Exponential Smoothing: " + string.Join(", ", exponentialSmoothing));
    }
}
```



