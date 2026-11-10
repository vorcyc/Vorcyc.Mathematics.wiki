
当前位置 : [首页](HOME_zh)/[信号处理模块](Module_SignalProcessing_zh)

# 信号处理模块 - Signal Processing Module

该模块提供了丰富的信号处理功能，涵盖了音效处理、特征提取、滤波、傅里叶变换、常用操作、信号定义与操作、变换操作和窗函数等多个方面，适用于各种信号处理需求。

> **0.9 迁移提示**：时域实信号请优先使用 `Signal`（`Vorcyc.Mathematics.SignalProcessing.Signals`）。滤波、变换、调制、特征提取、音效等子模块均已提供 `Signal` 重载；旧版 `DiscreteSignal` API 仍可用但已 `[Obsolete]`。操作与扩展方法见 [Signals](Module_SignalProcessing_Signals_zh) 与 [Operations](Module_SignalProcessing_Operations_zh)。

> **0.10.1 重组**：傅立叶家族已统一归入 `Vorcyc.Mathematics.SignalProcessing.Fourier` —— `Fft`、`Fft64`、`RealFft`、`RealFft64`、`Stft` 以及共享的 `FftButterflyFp32` / `FftButterflyFp64` SIMD/并行内核现均位于该命名空间。`RealOnlyFFT_Fp32` 已移除，请改用 `RealFft`（或需要完整复数 I/O 时使用 `Fft`）。详见 [傅立叶变换](Module_SignalProcessing_Fourier_zh)。

> **0.10.7：** 模态分解（EMD / EEMD / CEEMDAN / VMD / … / HHT）位于 `Transforms.ModeDecomposition`；见 [变换操作](Module_SignalProcessing_Transforms_zh#模态分解-mode-decomposition)。
>
> **0.10.18：** 泛型门面 `Fft<T>` / `RealFft<T>` / `HilbertTransform<T>`；模态分解样本缓冲留在 `T`；滤波核与 FDA 留在 `T`（`IirFilter<T>` / `FirFilter<T>` / `ZiFilter<T>` / `TransferFunction<T>` / `DesignFilter.*<T>` / BiQuad / OnePole / 模拟原型）。
>
> **0.10.19：** `Convolver<T>` / `OlaBlockConvolver<T>` / `OlsBlockConvolver<T>` / `ComplexConvolver<T>` 与 `Operation.Convolve<T>` / `CrossCorrelate<T>` / `BlockConvolve<T>` 让 FFT conv / xcorr / 块卷积 / 复数路径留在 `T`。现有 float 类型不动（OLA/OLS 的 `IEnumerable<double>` 旧构造函数仍会窄化）。
>
> **0.10.20：** `TransferFunction.ZpToTf` / `TransferFunction<T>.ZpToTf` 对空或 null 零点/极点返回恒等多项式 `[1]`。`new TransferFunction([], poles, gain)`（全极点）不再抛 `IndexOutOfRangeException`。
>
> **0.11.0：** `Operation` 上的 Welch 族与参数谱（[常用操作](Module_SignalProcessing_Operations_zh#19-谱估计0110)），以及单输入单输出系统辨识（[系统辨识](Module_SignalProcessing_Identification_zh)）。
>
> **0.11.1：** [自适应滤波器](Module_SignalProcessing_Filters_zh#自适应滤波器0111)：修复 `RlsFilter` / `NlmsFilter`，新增 30 余种算法（LMS 族、RLS / QRD-RLS / 最小二乘格型 / 滑动窗口 RLS、频域、复数值、多通道、Volterra 与核滤波器、谱线增强器、自适应陷波、工频干扰消除、FxLMS）。`ZiFilter.Change` 现在会同步 `Tf`，带阻设计在大衰减下不再丢失有效数字（复查 Chebyshev II 时发现）。

> **0.11.2：** [Kalman 趋势滤波与平滑](Module_SignalProcessing_Filters_zh#kalman-趋势滤波与平滑0112)（`KalmanTrend`、`KalmanTrendFilter`）：局部水平与局部趋势模型，跨越缺失样本并给出不确定度，遇到真实水平变化会让路的离群门限，以及等效窗长换算。
>
> **0.11.3：** [正弦、余弦、方波、锯齿和三角波](Module_SignalProcessing_Signals_zh#相位用-double0113)在 double 里计算相位，样点仍是 `float`。float 相位在大约 2^24 个样本之后会丢掉小数部分。

> 本模块的所有类型均的根命名空间为：Vorcyc.Mathematics.SignalProcessing

---

:ledger: 分成如下几个大类别：
- :bookmark: [音效处理](Module_SignalProcessing_Effects_zh)
- :bookmark: [特征提取器](Module_SignalProcessing_FeatureExtractors_zh)
- :bookmark: [其他音频特征计算](Module_SignalProcessing_Features_zh)
- :bookmark: [滤波器](Module_SignalProcessing_Filters_zh)
- :bookmark: [傅立叶变换](Module_SignalProcessing_Fourier_zh)
- :bookmark: [常用操作](Module_SignalProcessing_Operations_zh)
- :bookmark: [系统辨识](Module_SignalProcessing_Identification_zh)
- :bookmark: [信号定义和相关操作](Module_SignalProcessing_Signals_zh)
- :bookmark: [变换操作](Module_SignalProcessing_Transforms_zh)
- :bookmark: [窗函数](Module_SignalProcessing_Windowing_zh)
- :bookmark: [其它](Module_SignalProcessing_Others_zh)

---
