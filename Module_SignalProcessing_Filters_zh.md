当前位置 : [首页](HOME_zh)/[信号处理模块](Module_SignalProcessing_zh)/[一维滤波器](Module_SignalProcessing_Filters_zh)

# 信号处理模块 - Signal Processing Module
## 一维滤波器 - Filters

`Vorcyc.Mathematics.SignalProcessing.Filters` 命名空间包含多种一维滤波器类，包括自适应滤波器（LMS、NLMS、符号、LMF、变步长、比例式、仿射投影、RLS、QRD-RLS、滑动窗口 RLS、格型、频域、FxLMS、复数值、多通道、Volterra、核、谱线增强器、自适应陷波器、正弦干扰消除器等，详见 [自适应滤波器（0.11.1）](#自适应滤波器0111)）、基础滤波器（如 `FilterChain`、`FirFilter`、`IirFilter`、`StereoFilter` 等）、贝塞尔滤波器、双二阶滤波器、巴特沃斯滤波器、切比雪夫滤波器、椭圆滤波器、FIR 滤波器设计器、单极滤波器、多相滤波器、梳状滤波器、直流去除滤波器、去加重滤波器、Hilbert 滤波器、中值滤波器、移动平均滤波器、预加重滤波器、RASTA 滤波器、Savitzky-Golay 滤波器、Thiran 滤波器和维纳滤波器。这些类提供了丰富的滤波功能，适用于各种信号处理需求。

> **0.10.18**：滤波核、FDA 与模拟原型都有 `T` 轨（`float` / `double`），与现有 float 类型并存。`new IirFilter(IEnumerable<double>, …)` / `FirFilter(IEnumerable<double>)` / `ZiFilter(IEnumerable<double>, …)` 仍会窄成 float — 要保精度用泛型或 `*64`。

## Vorcyc.Mathematics.SignalProcessing.Filters.Base.IirFilter&lt;T&gt; / IirFilter64

`IirFilter<T>` 与 `IirFilter` 使用同一套 delay-line 差分方程，仅支持 `float` / `double`（`IOnlineFilter<T>`）。`IirFilter64` 即 `IirFilter<double>`。

```csharp
var tf = DesignFilter.IirLpTf(0.1, PrototypeButterworth.Poles<double>(4));
var f64 = new IirFilter<double>(tf);
double[] y = f64.ApplyTo(x);
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Base.TransferFunction&lt;T&gt;

系数、零极点（`Zeros` / `Poles` / `ZpToTf` / `TfToZp`）、`StateSpace` / `StateSpace<T>`、`Zi`、冲激响应、频响（`Fft<T>`）、`GroupDelay` / `PhaseDelay`、`Normalize` / `NormalizeAt`、串联 `*` / 并联 `+`。

> **0.10.20**：空 / null zpk → 恒等多项式 `[1]`。全极点 `new TransferFunction([], poles, gain)` 合法。

## Vorcyc.Mathematics.SignalProcessing.Filters.Base.FirFilter&lt;T&gt; / ZiFilter&lt;T&gt;

`FirFilter<T>` 是 delay-line FIR 核；`ZiFilter<T>` 带状态向量和 `ZeroPhase`（filtfilt）。`FirFilter64` / `ZiFilter64` 是 `double` 别名。

## FDA（T）

`DesignFilter.IirLpTf<T>` / `IirHpTf` / `IirBpTf` / `IirBsTf`、notch / peak / comb、SOS、`FirWin*` / `Fir` / `FirEquiripple*` / `Remez<T>`。原型：`PrototypeButterworth.Poles<T>`、Chebyshev I/II、椭圆、Bessel。设计包装（`Butterworth.LowPassFilter<T>`、BiQuad / OnePole cookbook 等）继承 `ZiFilter<T>` 或 `IirFilter<T>`。

极点滤波器设计的增益归一点：低通在 DC，高通在 Nyquist，带阻在 DC，带通在原型 DC 映射到的预畸变几何中心 `2*atan(sqrt(tan(pi*fLow) * tan(pi*fHigh)))`（不是边沿的算术中心；0.10.24 之前用的是算术中心）。因此偶数阶 Chebyshev I / 椭圆设计在该点的增益为 1，而 SciPy / MATLAB 是 `10^(-Rp/20)`。

## 自适应滤波器（0.11.1）

所有自适应滤波器都位于 `Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive` 命名空间。逐样本处理的类派生自 `AdaptiveFilter`（它是一个 `FirFilter`，因此 `Kernel` 返回权重）：`Process(input, desired)` 返回当前权重的**先验**输出 `y = wᵀx`，误差为 `desired - y`，随后权重会针对下一个样本进行自适应更新。其他类有各自独立的结构以及各自的 `Process…` 方法：`FrequencyDomainAdaptiveFilter`、`GalLatticeFilter`、`LslLatticeFilter`、`FxLmsFilter`、`AdaptiveLineEnhancer`、`AdaptiveNotchFilter`、`SinusoidalInterferenceCanceller`、`MultichannelNlmsFilter`、`KernelLmsFilter` 以及复数值滤波器（`ComplexAdaptiveFilter`）。

| 算法族 | 类 | 典型用途 |
|---|---|---|
| LMS | `LmsFilter`、`SignLmsFilter`（符号-符号）、`SignErrorLmsFilter`、`SignDataLmsFilter`、`NssLmsFilter`（归一化符号-符号）、`LmfFilter`、`BlockLmsFilter`、`VariableStepLmsFilter`（固定的逐抽头步长） | 开销最小；步长必须与输入功率相匹配 |
| 归一化 | `NlmsFilter`、`NlmfFilter`、`GngdFilter` | 步长与输入幅度无关（0 &lt; mu &lt; 2） |
| 抗直流偏置 | `OcNlmsFilter`（在线中心化 NLMS） | 输入 / 目标带有（漂移的）直流偏置 |
| 变步长 | `VssLmsFilter`、`GassLmsFilter` | 起步快且失调量小 |
| 鲁棒 | `SignErrorLmsFilter`、`LlncoshFilter`、`GmccFilter` | 期望信号中存在离群点 / 脉冲噪声 |
| 比例式 | `PnlmsFilter`、`IpnlmsFilter` | 稀疏冲激响应（如回声路径） |
| 仿射投影 | `ApaFilter` | 有色（相关）输入；介于 NLMS 与 RLS 之间 |
| 最小二乘 | `RlsFilter`、`QrdRlsFilter`、`SlidingWindowRlsFilter` | 收敛最快，每个样本 O(order²)；QR 形式在数值上更鲁棒；滑动窗口恰好在 `window` 个样本之后遗忘 |
| 频域 | `FrequencyDomainAdaptiveFilter` | 长滤波器（数千个抽头）、有色输入 |
| 格型 | `GalLatticeFilter`（梯度）、`LslLatticeFilter`（精确最小二乘） | 有色输入，每个样本 O(stages)；LSL 格型等价于无需矩阵的 RLS |
| 主动噪声控制 | `FxLmsFilter` | 控制器输出经次级通路到达误差传感器 |
| 窄带信号 | `AdaptiveLineEnhancer`、`AdaptiveNotchFilter`、`SinusoidalInterferenceCanceller` | 在噪声中提取 / 去除正弦信号：频率未知（跟踪）或频率已知（50 / 60 Hz 工频干扰） |
| 复数值 | `ComplexLmsFilter`、`ComplexNlmsFilter`、`ComplexRlsFilter` | I/Q（基带）信号：均衡器、波束形成器 |
| 多通道 | `MultichannelNlmsFilter` | 多个参考通道、一个期望信号（立体声回声消除、多传感器噪声消除、MISO 辨识） |
| 非线性 | `VolterraNlmsFilter`（二阶 Volterra）、`KernelLmsFilter`（量化核 LMS） | 弱非线性系统；任意光滑的非线性映射、时间序列预测 |

所有 `AdaptiveFilter` 共有的成员：

- `Order` – 抽头数；`Kernel` – 权重的副本。
- `Init(float[] weights)` – 设置权重，并重新开始算法的自适应状态（逆相关矩阵、运行中的步长等）；信号历史会保留。
- `Reset()` – 重新开始信号历史（整条延迟线以及算法保存的历史）和自适应状态；权重保持不变。
- `Process(input, desired, out error)` – 与 `Process` 相同，另外还会返回先验误差。
- `ProcessAll(input, desired, output, error)` – 对整个缓冲区进行自适应处理（不需要时 `output` 和 `error` 可以为空；`output` 可以与 `desired` 是同一个缓冲区）。与之不同，`ProcessAllSamples`、`ApplyTo` 和 `Process(sample)` 使用**冻结的**当前权重进行滤波；之后可以恢复自适应。`ProcessAllSamples` 和 `ApplyTo` 与所有 `FirFilter` 一样，会用 `order - 1` 个零把滤波器冲刷干净（输出比输入长 `order - 1` 个样本），所以之后的自适应是从填满零的延迟线开始的；要接着一个连续的信号流往下处理，请用 `Process(sample)` 逐个样本地滤波。`FirFilter.ProcessAllSamples` 自 0.11.1 起是虚方法，因此当自适应滤波器通过 `FirFilter` 引用使用时，这一点同样成立。

```csharp
// 1. 系统辨识：权重收敛到未知系统的冲激响应
var nlms = new NlmsFilter(32, 0.5f, 1e-3f);
nlms.ProcessAll(excitation, measured, default, default);
float[] impulseResponse = nlms.Kernel;

// 2. 自适应噪声消除：reference = 噪声拾取信号，primary = 信号 + 噪声
var anc = new NlmsFilter(64);
for (int n = 0; n < primary.Length; n++)
{
    anc.Process(reference[n], primary[n], out float cleaned);   // 误差即为消噪后的信号
    result[n] = cleaned;
}

// 3. 自适应谱线增强器：用信号自身的延迟副本来预测该信号
var ale = new AdaptiveLineEnhancer(order: 32, delay: 8);
ale.ProcessAll(x, enhanced, residual);                          // enhanced = 窄带（周期）部分

// 4. 50 Hz 工频干扰（fs = 1000 Hz）及其两个谐波：已知频率可得到最简单、最尖锐的陷波
var hum = new SinusoidalInterferenceCanceller(frequency: 50.0 / 1000, harmonics: 3, mu: 0.02);
hum.ProcessAll(ecg, cleanedEcg);

// 5. 频率未知（且在漂移）的正弦信号：自适应陷波器，Frequency 是它当前的频率估计值（单位：周期 / 样本）
var notch = new AdaptiveNotchFilter(initialFrequency: 0.2, poleRadius: 0.95, mu: 0.01);
notch.ProcessAll(x, y);
double f = notch.Frequency;

// 6. 复基带：先用已知符号训练均衡器，再用冻结的抽头进行滤波
var eq = new ComplexNlmsFilter(order: 11, mu: 0.5f);
for (int n = 0; n < training.Length; n++)
    eq.Process(received[n], training[n], out ComplexFp32 error);
ComplexFp32 equalized = eq.Process(nextReceivedSample);         // 不进行自适应

// 7. 非线性系统
var volterra = new VolterraNlmsFilter(order: 16, quadraticOrder: 4);                       // 线性 + 二阶 Volterra
var klms = new KernelLmsFilter(order: 3, mu: 0.5f, kernelWidth: 0.5f);                     // 一步预测：klms.Process(x[n], x[n + 1])
```

步长的选择：LMS 类算法的步长（`LmsFilter`、`LmfFilter`、符号类滤波器、`BlockLmsFilter`、`VssLmsFilter`、`GassLmsFilter`、`LlncoshFilter`、`GmccFilter`、`ComplexLmsFilter`）取决于输入的幅度，必须远小于 `2 / (order · input power)`，否则滤波器会发散；可以从 `0.01 … 0.1 / (order · input power)` 开始尝试。`NssLmsFilter` 每个样本使每个权重移动 `mu / (eps + ‖x‖²)`，因此每个抽头的步长会随输入功率的增大而缩小（而输入非常小时步长会变大）：请相应地缩放输入或选择 `mu`。归一化类和投影类算法（`NlmsFilter`、`GngdFilter`、`PnlmsFilter`、`IpnlmsFilter`、`ApaFilter`、`OcNlmsFilter`、`MultichannelNlmsFilter`、`ComplexNlmsFilter`、`FrequencyDomainAdaptiveFilter`、`GalLatticeFilter` 的 ladder 部分）无论输入幅度如何，在 `0 < mu < 2` 时都是稳定的（`VolterraNlmsFilter`：`mu + quadraticMu < 2`）。有色（相关）输入会拖慢所有 LMS 类算法；此时请使用 `ApaFilter`、`FrequencyDomainAdaptiveFilter`、`GalLatticeFilter` 或最小二乘滤波器（`RlsFilter`、`QrdRlsFilter`、`LslLatticeFilter`）。

0.11.1 中的变更：

- `RlsFilter` 已修复（遗忘因子小于 1 时它会发散，并且每个样本的代价为 O(order³)），详见其章节。
- `NlmsFilter` / `NlmfFilter`：归一化只使用 `order` 个抽头的功率。早期版本除以的是该功率的两倍，因此 `mu` 实际相当于 `mu / 2`。`NlmfFilter` 的默认步长现在为 0.05（之前为 0.75）。
- `LmsFilter`、`LmfFilter`、`SignLmsFilter` 和 `VariableStepLmsFilter` 的默认步长现在为 0.001（之前为 0.75，这会使它们在单位幅度的输入下发散）。
- `Reset()` 会清空整条延迟线（此前重复的那一半会残留旧数据），`Init()` 会重新开始自适应状态；`ProcessAllSamples` / `ApplyTo` 会使算法历史保持同步，因此使用冻结权重滤波之后可以继续进行自适应。为了使这一点在通过 `FirFilter` 引用使用时同样成立，`FirFilter.ProcessAllSamples` 的两个重载现在是 `virtual`（其他 `FirFilter` 的行为没有变化）。
- `SignLmsFilter` 遇到 NaN 样本时不再抛出 `ArithmeticException`（`Math.Sign` 会抛出该异常）；NaN 视为 0。
- `GassLmsFilter` 遵循 Mathews 和 Xie 的顺序：一个样本的步长已经包含该样本的梯度，并用于该样本自己的权重更新（此前它晚了一个样本才被使用）。`Mathews` 变体可以复现 padasip 的 `FilterVSLMS_Mathews` 的权重。
- 每个构造函数都会校验阶数（`ArgumentException`）；新增的类还会校验它们的其他参数。

与 [padasip](https://github.com/matousc89/padasip) 1.2.2 的对比（双精度，数据相同；测试 `AdaptiveExt_011_test` 内嵌了这些参考值）：`LmsFilter`、`NlmsFilter`、`SignLmsFilter`、`NssLmsFilter`、`RlsFilter`（`mu` = lambda，`eps` = 1 / `initCorrMatrix`）、`GngdFilter`、`GmccFilter`（padasip 的步长是 `mu · lambda · alpha`，其核宽度是 `lambda^(-1/alpha)`）、`LlncoshFilter`、`ApaFilter` 和 `GassLmsFilter`（`Mathews`）给出相同的权重。`LmfFilter` / `NlmfFilter` 在更新中保留了 `e⁴` 的导数所带的系数 4（`4 · mu · e³ · x`），padasip 则没有：传入 `mu / 4` 即可得到 padasip 的轨迹。

未包含：快速横向滤波器（在有限精度下数值不稳定；`LslLatticeFilter` 和 `QrdRlsFilter` 稳定地求解同一个最小二乘问题）、带有自适应递归部分的 IIR 自适应滤波器（输出误差、SHARF；`AdaptiveNotchFilter` 是其二阶特例）、多通道 RLS 和复数值格型滤波器。


> 以下类型均位于命名空间 ：Vorcyc.Mathematics.SignalProcessing.Filters

---

:ledger:目录  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.AdaptiveLineEnhancer 类](#vorcycmathematicssignalprocessingfiltersadaptiveadaptivelineenhancer-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.AdaptiveNotchFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveadaptivenotchfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.ApaFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveapafilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.BlockLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveblocklmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.ComplexAdaptiveFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivecomplexadaptivefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.FrequencyDomainAdaptiveFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivefrequencydomainadaptivefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.FxLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivefxlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GalLatticeFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivegallatticefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GassLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivegasslmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GmccFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivegmccfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GngdFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivegngdfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.IpnlmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveipnlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.KernelLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivekernellmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LlncoshFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivellncoshfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LmfFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivelmffilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivelmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LslLatticeFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivelsllatticefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.MultichannelNlmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivemultichannelnlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NlmfFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivenlmffilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NlmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivenlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NssLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivensslmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.OcNlmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveocnlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.PnlmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivepnlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.QrdRlsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveqrdrlsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.RlsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiverlsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignDataLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivesigndatalmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignErrorLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivesignerrorlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivesignlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SinusoidalInterferenceCanceller 类](#vorcycmathematicssignalprocessingfiltersadaptivesinusoidalinterferencecanceller-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SlidingWindowRlsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptiveslidingwindowrlsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VariableStepLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivevariablesteplmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VolterraNlmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivevolterranlmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VssLmsFilter 类](#vorcycmathematicssignalprocessingfiltersadaptivevsslmsfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.FilterChain 类](#vorcycmathematicssignalprocessingfiltersbasefilterchain-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.FirFilter 类](#vorcycmathematicssignalprocessingfiltersbasefirfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.IirFilter 类](#vorcycmathematicssignalprocessingfiltersbaseiirfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.IirFilter&lt;T&gt; / IirFilter64](#vorcycmathematicssignalprocessingfiltersbaseiirfiltert--iirfilter64)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.TransferFunction&lt;T&gt;](#vorcycmathematicssignalprocessingfiltersbasetransferfunctiont)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.StereoFilter 类](#vorcycmathematicssignalprocessingfiltersbasestereofilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.TransferFunction 类](#vorcycmathematicssignalprocessingfiltersbasetransferfunction-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Base.ZiFilter 类](#vorcycmathematicssignalprocessingfiltersbasezifilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.BandPassFilter 类](#vorcycmathematicssignalprocessingfiltersbesselbandpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.BandStopFilter 类](#vorcycmathematicssignalprocessingfiltersbesselbandstopfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.HighPassFilter 类](#vorcycmathematicssignalprocessingfiltersbesselhighpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.LowPassFilter 类](#vorcycmathematicssignalprocessingfiltersbessellowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.PrototypeBessel 类](#vorcycmathematicssignalprocessingfiltersbesselprototypebessel-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.AllPassFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadallpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.BandPassFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadbandpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.BiQuadFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadbiquadfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.HighPassFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadhighpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.HighShelfFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadhighshelffilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.LowPassFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadlowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.LowShelfFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadlowshelffilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.NotchFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadnotchfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.PeakFilter 类](#vorcycmathematicssignalprocessingfiltersbiquadpeakfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.BandPassFilter 类](#vorcycmathematicssignalprocessingfiltersbutterworthbandpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.BandStopFilter 类](#vorcycmathematicssignalprocessingfiltersbutterworthbandstopfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.HighPassFilter 类](#vorcycmathematicssignalprocessingfiltersbutterworthhighpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.LowPassFilter 类](#vorcycmathematicssignalprocessingfiltersbutterworthlowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.PrototypeButterworth 类](#vorcycmathematicssignalprocessingfiltersbutterworthprototypebutterworth-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.BandPassFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevi-bandpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.BandStopFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevi-bandstopfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.HighPassFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevi-highpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.LowPassFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevi-lowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.PrototypeChebyshevI 类](#vorcycmathematicssignalprocessingfilterschebyshevi-prototypechebyshevi-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.BandPassFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevii-bandpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.BandStopFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevii-bandstopfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.HighPassFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevii-highpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.LowPassFilter 类](#vorcycmathematicssignalprocessingfilterschebyshevii-lowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.PrototypeChebyshevII 类](#vorcycmathematicssignalprocessingfilterschebyshevii-prototypechebyshevii-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.BandPassFilter 类](#vorcycmathematicssignalprocessingfilterstellipticbandpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.BandStopFilter 类](#vorcycmathematicssignalprocessingfilterstellipticbandstopfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.HighPassFilter 类](#vorcycmathematicssignalprocessingfilterstelliptichighpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.LowPassFilter 类](#vorcycmathematicssignalprocessingfilterstellipticlowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.PrototypeElliptic 类](#vorcycmathematicssignalprocessingfilterstellipticprototypeelliptic-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Fda.DesignFilter 类](#vorcycmathematicssignalprocessingfiltersfdadesignfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Fda.FilterBanks 类](#vorcycmathematicssignalprocessingfiltersfdafilterbanks-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Fda.Remez 类](#vorcycmathematicssignalprocessingfiltersfdaremez-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Fda.VtlnWarper 类](#vorcycmathematicssignalprocessingfiltersfdavtlnwarper-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.HighPassFilter 类](#vorcycmathematicssignalprocessingfiltersonepolehighpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.LowPassFilter 类](#vorcycmathematicssignalprocessingfiltersonepolelowpassfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.OnePoleFilter 类](#vorcycmathematicssignalprocessingfiltersonepoleonepolefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.Polyphase.PolyphaseSystem 类](#vorcycmathematicssignalprocessingfilterspolyphasepolyphasesystem-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.CombFeedbackFilter 类](#vorcycmathematicssignalprocessingfilterscombfeedbackfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.CombFeedforwardFilter 类](#vorcycmathematicssignalprocessingfilterscombfeedforwardfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.DcRemovalFilter 类](#vorcycmathematicssignalprocessingfiltersdcremovalfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.DeEmphasisFilter 类](#vorcycmathematicssignalprocessingfiltersdeemphasisfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.HilbertFilter 类](#vorcycmathematicssignalprocessingfiltershilbertfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.MedianFilter 类](#vorcycmathematicssignalprocessingfiltersmedianfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.MedianFilter2 类](#vorcycmathematicssignalprocessingfiltersmedianfilter2-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.MovingAverageFilter 类](#vorcycmathematicssignalprocessingfiltersmovingaveragefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.MovingAverageRecursiveFilter 类](#vorcycmathematicssignalprocessingfiltersmovingaveragerecursivefilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.PreEmphasisFilter 类](#vorcycmathematicssignalprocessingfilterspreemphasisfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.RastaFilter 类](#vorcycmathematicssignalprocessingfiltersrastafilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.SavitzkyGolayFilter 类](#vorcycmathematicssignalprocessingfilterssavitzkygolayfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.ThiranFilter 类](#vorcycmathematicssignalprocessingfiltersthiranfilter-类)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Filters.WienerFilter 类](#vorcycmathematicssignalprocessingfilterswienerfilter-类)  
- :bookmark: [卡尔曼滤波器](#卡尔曼滤波器)  
- :bookmark: [Kalman 趋势滤波与平滑（0.11.2）](#kalman-趋势滤波与平滑0112)  

---


> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive 命名空间。

**参数、尺寸与非有限样本（0.11.1）。**
- 数值参数（步长、`eps`、`leakage`、遗忘因子、正则化项、核宽度，以及传给 `Init` 的权重）必须是有限数：NaN 和无穷大会抛出 `ArgumentOutOfRangeException`（`Init` 抛出 `ArgumentException`，并保持滤波器不变），不为正的 `mu`、为负的 `eps` 或 `leakage`、以及与步长的乘积超过 1 的 `leakage` 也一样。数组放不下的尺寸（例如 `RlsFilter` 的 `order · order` 矩阵）会在分配任何内存之前抛出 `ArgumentOutOfRangeException`。
- 输入或期望信号中的 NaN 或无穷大样本不会引起自适应，也绝不会到达权重或状态；样本离开滤波器之后，滤波器照常继续工作。非有限的输入样本在延迟线中时，输出和误差都不是有限数。`GalLatticeFilter` 和 `LslLatticeFilter` 把这样的样本整个跳过并为它返回 NaN，`AdaptiveNotchFilter` 让它直通。
- `ComplexAdaptiveFilter.Weights` 和 `MultichannelNlmsFilter.GetWeights` 返回抽头的副本。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LmfFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LmfFilter 是一个用于实现最小均方四次（Least-Mean-Fourth）自适应滤波算法的类。

### 属性

#### 1. Mu
- `private readonly float _mu`
  - 获取或设置滤波器的步长因子。

#### 2. Leakage
- `private readonly float _leakage`
  - 获取或设置滤波器的泄漏因子。

### 方法

#### 1. 构造函数
- `public LmfFilter(int order, float mu = 0.001f, float leakage = 0)`
  - 构造一个给定阶数的 LmfFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `mu`: 步长因子，默认值为 0.001（0.11.1 之前为 0.75，这会使滤波器在单位幅度的输入下发散）。更新量与误差的立方成正比，因此应取较小的值。
    - `leakage`: 泄漏因子，默认值为 0。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 LmfFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class LmfFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、步长因子和泄漏因子
        int order = 4;
        float mu = 0.001f;
        float leakage = 0.01f;

        // 创建 LmfFilter 实例
        LmfFilter filter = new LmfFilter(order, mu, leakage);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LmsFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LmsFilter 是一个用于实现最小均方（Least-Mean-Squares）自适应滤波算法的类。

### 属性

#### 1. Mu
- `private readonly float _mu`
  - 获取或设置滤波器的步长因子。

#### 2. Leakage
- `private readonly float _leakage`
  - 获取或设置滤波器的泄漏因子。

### 方法

#### 1. 构造函数
- `public LmsFilter(int order, float mu = 0.001f, float leakage = 0)`
  - 构造一个给定阶数的 LmsFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `mu`: 步长因子，默认值为 0.001（0.11.1 之前为 0.75，这会使滤波器在单位幅度的输入下发散）。它必须远小于 2 / (order · input power)；输入幅度未知时请使用 `NlmsFilter`。
    - `leakage`: 泄漏因子，默认值为 0。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 LmsFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class LmsFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、步长因子和泄漏因子
        int order = 4;
        float mu = 0.001f;
        float leakage = 0.01f;

        // 创建 LmsFilter 实例
        LmsFilter filter = new LmsFilter(order, mu, leakage);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NlmfFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NlmfFilter 是一个用于实现归一化最小均方四次（Normalized Least-Mean-Fourth）自适应滤波算法的类。

### 属性

#### 1. Mu
- `private readonly float _mu`
  - 获取或设置滤波器的步长因子。

#### 2. Eps
- `private readonly float _eps`
  - 获取或设置滤波器的归一化因子。

#### 3. Leakage
- `private readonly float _leakage`
  - 获取或设置滤波器的泄漏因子。

### 方法

#### 1. 构造函数
- `public NlmfFilter(int order, float mu = 0.05f, float eps = 1, float leakage = 0)`
  - 构造一个给定阶数的 NlmfFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `mu`: 步长因子，默认值为 0.05（0.11.1 之前为 0.75）。更新量与误差的立方成正比：当 4 · mu · error² 接近 2 时滤波器会发散，因此应取较小的值。
    - `eps`: 归一化因子，加到回归向量（最近 `order` 个输入样本）的功率上，默认值为 1。
    - `leakage`: 泄漏因子，默认值为 0。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 NlmfFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class NlmfFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、步长因子、归一化因子和泄漏因子
        int order = 4;
        float mu = 0.05f;
        float eps = 1.0f;
        float leakage = 0.01f;

        // 创建 NlmfFilter 实例
        NlmfFilter filter = new NlmfFilter(order, mu, eps, leakage);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NlmsFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NlmsFilter 是一个用于实现归一化最小均方（Normalized Least-Mean-Squares）自适应滤波算法的类。

### 属性

#### 1. Mu
- `private readonly float _mu`
  - 获取或设置滤波器的步长因子。

#### 2. Eps
- `private readonly float _eps`
  - 获取或设置滤波器的归一化因子。

#### 3. Leakage
- `private readonly float _leakage`
  - 获取或设置滤波器的泄漏因子。

### 方法

#### 1. 构造函数
- `public NlmsFilter(int order, float mu = 0.75f, float eps = 1, float leakage = 0)`
  - 构造一个给定阶数的 NlmsFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `mu`: 步长因子，默认值为 0.75；无论输入幅度如何，在 0 &lt; mu &lt; 2 时都是稳定的。
    - `eps`: 归一化因子，加到回归向量（最近 `order` 个输入样本）的功率上，默认值为 1。应取远小于输入预期功率的值。
    - `leakage`: 泄漏因子，默认值为 0。

> **0.11.1**：归一化只使用 `order` 个抽头的功率。早期版本对重复的（双倍长度的）延迟线求平方和，即除以了两倍的功率，因此 `mu` 实际相当于 `mu / 2`。`NlmfFilter` 以同样的方式修复。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 NlmsFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class NlmsFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、步长因子、归一化因子和泄漏因子
        int order = 4;
        float mu = 0.75f;
        float eps = 1.0f;
        float leakage = 0.01f;

        // 创建 NlmsFilter 实例
        NlmsFilter filter = new NlmsFilter(order, mu, eps, leakage);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.RlsFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.RlsFilter 是一个用于实现带指数遗忘的递归最小二乘（Recursive-Least-Squares）自适应滤波算法的类。逆相关矩阵以双精度保存，每个样本的更新代价为 O(order²)。

> **0.11.1**：已修复。旧实现没有累积逆相关矩阵更新中的矩阵乘积（只保留了它的最后一项），因此矩阵永远不会收缩：当 lambda &lt; 1 时它按指数增长，输出在大约 83 / (1 - lambda) 个样本后溢出为 NaN（默认值 0.99 时为 8300 个样本），并且每个样本的更新代价为 O(order³)。现在该滤波器与教科书算法一致，64 个抽头时速度约快 100 倍。全零的回归向量（数字静音）会被跳过，因此静音间隙不会改动滤波器（权重和矩阵）；矩阵的增长是有界的（上限为其初始迹的 1e16 倍，远高于任何电平合理的信号所能产生的值：矩阵每个抽头大约增长到 `(1 - lambda) / input power`），因此从不激励输入空间某一部分的输入（常数、纯音）无法使它溢出。结果与输入的幅度无关。

### 属性

#### 1. Lambda
- `private readonly double _lambda`
  - 获取或设置滤波器的遗忘因子。

#### 2. InverseCorrMatrix
- `private readonly double[] _p`
  - 获取或设置滤波器的逆相关矩阵（按行主序存储，对称）。

#### 3. Gains
- `private readonly double[] _gains`
  - 获取或设置滤波器的增益系数向量。

#### 4. Regressor
- `private readonly double[] _x`
  - 获取或设置双精度的回归向量（最近 `order` 个输入样本）。

### 方法

#### 1. 构造函数
- `public RlsFilter(int order, float lambda = 0.99f, float initCorrMatrix = 1e2f)`
  - 构造一个给定阶数的 RlsFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `lambda`: 遗忘因子，取值范围为 (0, 1]，默认值为 0.99。
    - `initCorrMatrix`: 初始化逆相关矩阵的值（该矩阵为 `initCorrMatrix · I`），默认值为 1e2f。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 RlsFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class RlsFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、遗忘因子和初始化逆相关矩阵的值
        int order = 4;
        float lambda = 0.99f;
        float initCorrMatrix = 1e2f;

        // 创建 RlsFilter 实例
        RlsFilter filter = new RlsFilter(order, lambda, initCorrMatrix);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignLmsFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignLmsFilter 是一个用于实现符号-符号最小均方（Sign-Sign Least-Mean-Squares）自适应滤波算法的类：每个权重在每个样本上变化 ±`mu`，即 `w += mu · sign(e) · sign(x)`。另外两种符号变体请参见 `SignErrorLmsFilter` 和 `SignDataLmsFilter`。

### 属性

#### 1. Mu
- `private readonly float _mu`
  - 获取或设置滤波器的步长因子。

#### 2. Leakage
- `private readonly float _leakage`
  - 获取或设置滤波器的泄漏因子。

### 方法

#### 1. 构造函数
- `public SignLmsFilter(int order, float mu = 0.001f, float leakage = 0)`
  - 构造一个给定阶数的 SignLmsFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `mu`: 步长因子，默认值为 0.001（0.11.1 之前为 0.75）。它是每个权重在每个样本上的绝对变化量，因此必须远小于权重的幅值。
    - `leakage`: 泄漏因子，默认值为 0。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 SignLmsFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class SignLmsFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、步长因子和泄漏因子
        int order = 4;
        float mu = 0.001f;
        float leakage = 0.01f;

        // 创建 SignLmsFilter 实例
        SignLmsFilter filter = new SignLmsFilter(order, mu, leakage);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VariableStepLmsFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VariableStepLmsFilter 是一个用于实现 LMS 自适应滤波算法的类，其每个抽头都有各自独立且**固定**的步长（`w[i] += mu[i] · e · x[i]`）。这些步长不会随时间变化；若需要随误差自适应调整的步长，请参见 `VssLmsFilter` 和 `GassLmsFilter`。

### 属性

#### 1. Mu
- `private readonly float[] _mu`
  - 获取或设置滤波器的步长因子数组。

#### 2. Leakage
- `private readonly float _leakage`
  - 获取或设置滤波器的泄漏因子。

### 方法

#### 1. 构造函数
- `public VariableStepLmsFilter(int order, float[]? mu = null, float leakage = 0)`
  - 构造一个给定阶数的 VariableStepLmsFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `mu`: 步长因子数组（每个抽头一个值），默认每个抽头为 0.001（0.11.1 之前为 0.75）。
    - `leakage`: 泄漏因子，默认值为 0。

#### 2. Process
- `public override float Process(float input, float desired)`
  - 处理输入和期望信号的一个样本，并自适应调整滤波器系数。
  - 参数:
    - `input`: 输入信号的样本。
    - `desired`: 期望信号的样本。
  - 返回值: 滤波器输出的样本。

### 代码示例
以下是一个使用 VariableStepLmsFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive;

public class VariableStepLmsFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、步长因子数组和泄漏因子
        int order = 4;
        float[] mu = { 0.001f, 0.0008f, 0.0006f, 0.0004f };
        float leakage = 0.01f;

        // 创建 VariableStepLmsFilter 实例
        VariableStepLmsFilter filter = new VariableStepLmsFilter(order, mu, leakage);

        // 定义输入信号和期望信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };
        float[] desiredSignal = { 1.5f, 2.5f, 3.5f, 4.5f, 5.5f };

        // 处理信号并输出结果
        for (int i = 0; i < inputSignal.Length; i++)
        {
            float output = filter.Process(inputSignal[i], desiredSignal[i]);
            Console.WriteLine($"Input: {inputSignal[i]}, Desired: {desiredSignal[i]}, Output: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.AdaptiveLineEnhancer 类

`AdaptiveLineEnhancer`（自适应谱线增强器，ALE）将信号的窄带（周期）部分与其宽带（噪声）部分分离。自适应预测器根据至少 `delay` 个样本之前的样本来估计当前样本：正弦信号在这样的间隔上仍然可以预测，而在 `delay` 个样本上不相关的噪声则不能。预测器的**输出**就是增强后的窄带信号，预测**误差**是宽带残差（`input - enhanced`）。延迟必须长于噪声的相关长度（白噪声为 1），滤波器必须长于需要增强的最低频率所对应的周期；滤波器越长，通带越窄（对于白噪声中信噪比为 −3 dB 的正弦信号，在 `mu` = 0.05 时，32 抽头的增强器约可提升 10 dB，64 抽头的约可提升 12 dB）。

- `public AdaptiveLineEnhancer(int order, int delay = 1, float mu = 0.05f, float eps = 1e-3f)` – 预测器是一个 `NlmsFilter`；`mu` 较小时通带较窄，起步较慢。
- `public AdaptiveLineEnhancer(AdaptiveFilter filter, int delay = 1)` – 任何自适应滤波器都可以作为预测器（例如用 `RlsFilter` 以获得更快的跟踪）。
- `public float Process(float input)`、`public float Process(float input, out float residual)` – 返回增强后的样本。
- `public void ProcessAll(ReadOnlySpan<float> input, Span<float> enhanced, Span<float> residual = default)`
- `public AdaptiveFilter Filter { get; }`（其 `Kernel` 即为预测器）、`public int Delay { get; }`、`public void Reset()`（重新开始历史和自适应状态，保留权重）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.AdaptiveNotchFilter 类

`AdaptiveNotchFilter` 是 Nehorai 提出的自适应 IIR 陷波滤波器：受约束的二阶节 `H(z) = (1 + a z⁻¹ + z⁻²) / (1 + r a z⁻¹ + r² z⁻²)`（`a = −2 cos(2π f)`）的零点位于单位圆上频率 `f` 处，极点位于半径 `r` 处。系数 `a` 按输出功率的归一化梯度下降进行更新，因此陷波会移动到最强正弦信号的频率并将其去除，而频谱的其余部分几乎以单位增益通过（对白噪声为 0.2 dB）。它可以从很远的初始频率锁定到目标频率（0.2 → 0.1、0.03 或 0.4 周期 / 样本，只需几百个样本），并能跟随变化的频率。极点半径决定陷波的宽度，在 −3 dB 处约为 `2π(1 − r)` rad / 样本：半径接近 1 时陷波很窄，除正弦信号外几乎不会多去除其他成分，但自适应得更慢。对于**已知**的频率，请使用 `SinusoidalInterferenceCanceller`。

- `public AdaptiveNotchFilter(double initialFrequency = 0.1, double poleRadius = 0.95, double mu = 0.01, double averaging = 0.99)`
  - `initialFrequency`: 起始频率，单位为周期 / 样本，取值范围为 (0, 0.5)。`poleRadius`: 极点半径，取值范围为 (0, 1)。`mu`: 频率自适应的归一化步长，通常为 0.001 … 0.05（值越大，跟踪越快，抖动也越大）。`averaging`: 归一化所用功率估计的遗忘因子，取值范围为 [0, 1)。
- `public float Process(float input)`、`public void ProcessAll(ReadOnlySpan<float> input, Span<float> output)`
- `public double Frequency { get; }` – 陷波当前的频率，单位为周期 / 样本（乘以采样率即得到 Hz），`public double PoleRadius { get; }`，`public void Reset()`（恢复起始频率并清空历史）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.ApaFilter 类

`ApaFilter` 是仿射投影算法（affine projection algorithm，APA）。一次更新会同时减小最近 `projectionOrder` 个回归向量的后验误差：`w += mu · U (UᵀU + delta·I)⁻¹ e`。对于有色（相关）输入，它的收敛速度比 `NlmsFilter` 快得多，每个样本的代价为 O(order · projectionOrder²)；`projectionOrder = 1` 时即为 NLMS（`eps = delta`）。

- `public ApaFilter(int order, int projectionOrder = 4, float mu = 0.5f, float delta = 1e-3f)`
  - `projectionOrder`: 一次更新所使用的回归向量个数，通常为 2 … 16。
  - `mu`: 步长因子，在 0 &lt; mu &lt; 2 时是稳定的。
  - `delta`: 投影矩阵的正则化项；应取远小于输入在 `order` 个样本上的预期功率的值。
- `public int ProjectionOrder { get; }`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.BlockLmsFilter 类

`BlockLmsFilter` 在一个块内累积梯度 `e · x`，每个块只用平均梯度更新一次权重：`w += mu · (1 / blockSize) · Σ e · x`。块内权重保持不变。无论块大小如何，其稳定性规则都与 `LmsFilter` 相同；`blockSize = 1` 时恰好就是 LMS。若要以频域方式实现长滤波器，请参见 `FrequencyDomainAdaptiveFilter`。

- `public BlockLmsFilter(int order, int blockSize = 16, float mu = 0.005f, float leakage = 0)`
- `public int BlockSize { get; }`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.ComplexAdaptiveFilter 类

`ComplexAdaptiveFilter` 是用于复数值信号（`ComplexFp32`）的自适应滤波器的基类：I/Q 数据流、信道均衡器、波束形成器。该滤波器是带复数抽头 `h` 的 FIR 滤波器 `y(n) = Σ h[k] · x(n−k)`，误差为 `e = d − y`（不取共轭）。它不是 `FirFilter`：它处理的是 `ComplexFp32`。派生类：

| 类 | 更新 |
|---|---|
| `ComplexLmsFilter` | `h += μ · e · conj(x)` |
| `ComplexNlmsFilter` | `h += μ · e · conj(x) / (ε + ‖x‖²)` |
| `ComplexRlsFilter` | 指数加权最小二乘，使用 Hermitian 逆相关矩阵（双精度，每个样本 O(order²)；与 `RlsFilter` 一样跳过静音、限制增长） |

抽头沿回归向量的**共轭**方向移动：将输入旋转 `e^{jθ}`、期望信号旋转 `e^{jφ}`，会使抽头旋转 `e^{j(φ−θ)}`。对于实值数据（虚部为零），这些滤波器恰好就是 `LmsFilter`、`NlmsFilter` 和 `RlsFilter`。

- `public ComplexLmsFilter(int order, float mu = 0.001f, float leakage = 0)`
- `public ComplexNlmsFilter(int order, float mu = 0.5f, float eps = 1e-3f, float leakage = 0)` – 在 0 &lt; mu &lt; 2 时是稳定的。
- `public ComplexRlsFilter(int order, float lambda = 0.99f, float initCorrMatrix = 1e2f)` – `lambda` 的取值范围为 (0, 1]。
- 基类的成员：`Order`；`ComplexFp32[] Weights`（抽头 `h[0]`、`h[1]`、… 的副本）；`Init(ReadOnlySpan<ComplexFp32> weights)`（设置抽头并重新开始自适应状态，保留历史）；`Reset()`（重新开始历史和自适应状态，保留抽头）；`ComplexFp32 Process(ComplexFp32 input)`（用当前抽头滤波，不进行自适应）；`Process(input, desired)`（进行自适应，返回先验输出）；`Process(input, desired, out error)`；`ProcessAll(input, desired, output, error)`（`output` 和 `error` 可以为空）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.FrequencyDomainAdaptiveFilter 类

`FrequencyDomainAdaptiveFilter` 是分区分块频域自适应滤波器（partitioned block frequency-domain adaptive filter，PBFDAF / 多延迟滤波器，overlap-save）。信号以每块 `blockSize` 个样本为单位进行处理；由 `blockSize · partitions` 个抽头构成的滤波器被拆分为 `partitions` 个子滤波器，这些子滤波器在频域中进行卷积和自适应更新，并且每个频点都按该频点上的输入功率进行归一化。对于白色输入，它的收敛情况与 `NlmsFilter` 类似，对于有色输入则快得多；它每个样本的代价随 log(blockSize) 增长，而不是随滤波器阶数增长，因此它是长滤波器（例如具有数千个抽头的声学回声路径）的首选。`partitions = 1` 时即为经典的 FDAF。它不是 `AdaptiveFilter`：它按块工作，并且一个块的输出不依赖于其后的样本（无延迟）。

- `public FrequencyDomainAdaptiveFilter(int blockSize, int partitions = 1, float mu = 0.5f, float forgetting = 0.9f, float eps = 1e-3f, bool constrained = true)`
  - `blockSize`: 每块的样本数，必须是 2 的幂；同时也是每个分区的长度以及每次权重更新所对应的样本数。
  - `partitions`: 分区数；滤波器阶数为 `blockSize · partitions`。
  - `mu`: 步长因子，含义与 `NlmsFilter` 相同（0 &lt; mu &lt; 2）。
  - `forgetting`: 每个频点功率估计的遗忘因子，取值范围为 [0, 1)。
  - `eps`: 每个频点归一化的正则化项。
  - `constrained`: 将每个分区的梯度约束在其自身的长度内。关闭它可以为每个分区、每个块节省两次 FFT，但除非冲激响应远短于滤波器，否则权重会有偏差。
- `public void ProcessBlock(ReadOnlySpan<float> input, ReadOnlySpan<float> desired, Span<float> output)` – 恰好处理一个块，自适应更新权重，并返回使用此次更新之前的权重计算出的输出。
- `public int ProcessAll(ReadOnlySpan<float> input, ReadOnlySpan<float> desired, Span<float> output)` – 处理所有完整的块，并返回已处理的样本数（`BlockSize` 的整数倍）。
- `public float[] Kernel { get; }`、`public void Init(ReadOnlySpan<float> weights)`、`public void Reset()`、`Order`、`BlockSize`、`Partitions`。

```csharp
// 1024-tap model of an echo path: 8 partitions of 128 samples
var fdaf = new FrequencyDomainAdaptiveFilter(blockSize: 128, partitions: 8, mu: 0.5f);
int processed = fdaf.ProcessAll(farEnd, microphone, estimate);
float[] impulseResponse = fdaf.Kernel;
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.FxLmsFilter 类

`FxLmsFilter` 是主动噪声控制（active noise control，ANC）中的 filtered-x LMS 算法。控制器输出 `y` 经过次级通路 `S` 到达误差传感器，因此参考信号在用于 LMS 更新之前，会先用 `S` 的估计进行滤波。`x` 是参考信号（噪声拾取），`y` 是控制器输出，它必须从扰动中**减去**，误差 `e = d - S * y` 是误差传感器测得的残余噪声。`Process(reference, error)` 用误差样本自适应调整权重，并返回针对新参考样本的控制器输出；当次级通路至少有一个样本的延迟时，时刻 `n` 的误差只取决于之前样本的输出。

- `public FxLmsFilter(int order, ReadOnlySpan<float> secondaryPath, float mu = 0.1f, bool normalized = true, float eps = 1e-3f, float leakage = 0)`
  - `secondaryPath`: 次级通路估计的冲激响应。
  - `normalized`: 按滤波后参考信号的功率对步长进行归一化（FxNLMS）。
- `public float Process(float reference, float error)`、`Kernel`、`Init(ReadOnlySpan<float>)`、`Reset()`、`Order`。

```csharp
var anc = new FxLmsFilter(order: 32, secondaryPath: estimatedS, mu: 0.1f);
for (int n = 0; n < length; n++)
{
    float e = d[n] - secondaryPathOutput(n);   // residual noise: e = d - (s * y)
    y[n] = anc.Process(x[n], e);
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GalLatticeFilter 类

`GalLatticeFilter` 是格型-梯形（lattice-ladder）形式的梯度自适应格型（gradient adaptive lattice，GAL）滤波器（联合过程估计器）：由 `stages` 级构成的格型结构将输入去相关，得到后向预测误差，自适应梯形（ladder）结构再将这些误差组合起来估计期望信号；两部分都通过归一化梯度步进行自适应更新。其收敛不依赖于输入的特征值分散度，因此对于有色输入它比 `LmsFilter` 快得多，每个样本的代价为 O(stages)。反射系数梯度更新中的噪声会限制精度：对于非常干净（高信噪比）的系统辨识，请优先使用 `RlsFilter` / `QrdRlsFilter`。其等效的横向滤波器有 `stages + 1` 个抽头。它不是 `AdaptiveFilter`。

- `public GalLatticeFilter(int stages, float muLattice = 0.001f, float muLadder = 0.3f, float beta = 0.99f, float eps = 1e-6f)`
  - `muLattice`: 反射系数的步长因子；系数中的噪声随其平方根增长，因此应取较小的值（0.0005 … 0.01）。
  - `muLadder`: 梯形系数的步长因子，含义与 `NlmsFilter` 相同（0 &lt; muLadder &lt; 2）。
  - `beta`: 能量估计的遗忘因子，取值范围为 [0, 1)。
- `public float Process(float input, float desired)` – 返回先验输出。
- `public float[] ReflectionCoefficients { get; }`、`public float[] LadderCoefficients { get; }`、`Stages`、`public void Reset()`（从头重新开始滤波器）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GassLmsFilter 类

`GassLmsFilter` 是梯度自适应步长（gradient adaptive step-size）LMS 滤波器：步长按平方误差的梯度下降来更新，`mu(n) = mu(n-1) + rho · e(n) · x(n)ᵀ psi(n)`，其中 `psi(n)` 跟踪权重关于步长的导数；新的步长用于同一个样本的权重更新（Mathews 和 Xie 的顺序）。步长被限制在 [`muMin`, `muMax`] 之内；`Mu` 返回当前步长。

| `GassVariant` | `psi(n+1)` |
|---|---|
| `Benveniste` | `(I - mu x xᵀ) psi + e x`（精确形式；有色输入的最佳选择） |
| `Ang` | `alpha · psi + e x` |
| `Mathews` | `e x`（即 `mu(n) = mu(n-1) + rho · e(n) e(n-1) x(n)ᵀ x(n-1)`；权重与 padasip 的 `FilterVSLMS_Mathews` 相同） |

- `public GassLmsFilter(int order, GassVariant variant = GassVariant.Benveniste, float? mu = null, float? rho = null, float alpha = 0.9f, float? muMin = null, float? muMax = null, float leakage = 0)`
  - `mu`: 初始步长，省略时为 `muMax / 2`。`rho`: 元步长（meta step），省略时为 `0.01 / order²`。`muMax`: 省略时为 `0.1 / order`（单位输入功率）；它必须远小于 `2 / (order · input power)`。`muMin`: 省略时为 `muMax / 10`。`alpha` 仅用于 `Ang`。
- `public float Mu { get; }`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GmccFilter 类

`GmccFilter` 是广义最大相关熵准则（generalized maximum correntropy criterion，GMCC）滤波器：`w += mu · |e|^(alpha-1) · sign(e) · exp(-(|e| / beta)^alpha) · x`。远大于 `beta` 的误差（离群点）所得到的权重趋近于零，因此该滤波器对脉冲噪声具有鲁棒性；`alpha = 2` 时即为经典的最大相关熵准则（MCC）算法。

- `public GmccFilter(int order, float mu = 0.001f, float alpha = 2, float beta = 1, float leakage = 0)`
  - `alpha`: 核函数的形状参数，不小于 1。`beta`: 核函数的宽度；超过它的误差会被抑制。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.GngdFilter 类

`GngdFilter` 是广义归一化梯度下降算法（generalized normalized gradient descent，Mandic 2004）：一种 NLMS，其正则化项本身也通过梯度下降进行自适应调整，`w += mu / (epsilon(n) + ‖x‖²) · e · x`。对于非平稳和非线性输入，它仍保持稳定。`rho = 0` 时即为 NLMS。

- `public GngdFilter(int order, float mu = 0.75f, float eps = 1, float rho = 0.1f, float leakage = 0)`
  - `eps`: `epsilon(n)` 的初始值。`rho`: epsilon 自适应的步长。
- `public float Epsilon { get; }`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.IpnlmsFilter 类

`IpnlmsFilter` 是改进的比例式 NLMS（improved proportionate NLMS，Benesty 和 Gay 2002）：每个抽头的步长是均分份额（NLMS）与正比于其权重幅值的份额（PNLMS）的混合，因此对稀疏的冲激响应收敛快，对分散的冲激响应则保持鲁棒。`alpha = -1` 时即为 NLMS。

- `public IpnlmsFilter(int order, float mu = 0.5f, float alpha = 0, float eps = 1e-3f)`
  - `alpha`: 比例性参数，取值范围为 [-1, 1)；0 是一个较好的折中（取 1 时，每个增益都会与其权重成正比，而权重在起始时为零，因此滤波器永远无法起步）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.KernelLmsFilter 类

`KernelLmsFilter` 是量化核 LMS（quantized kernel LMS，QKLMS，Chen 等 2012），是一种非线性自适应滤波器，它学习从最新的 `order` 个输入样本 `u(n) = [x(n), …, x(n−order+1)]` 到期望信号的任意光滑映射：`y(n) = Σ αᵢ · exp(−‖u(n) − cᵢ‖² / (2σ²))`，即以已存储的输入向量 `cᵢ` 为中心、项数不断增长的高斯核之和。误差 `e = d − y` 按核特征空间中的 LMS 规则来学习：新的输入向量成为系数为 `μ · e` 的新中心，除非已有的某个中心比量化尺寸更近，此时改为更新最近中心的系数。这使字典保持较小（量化尺寸为 0 时即为存储每个输入的普通 KLMS）；达到 `MaxDictionarySize` 后字典不再增长，只更新最近的中心。核宽度和量化尺寸与输入信号使用相同的单位，因此应把信号缩放到 1 左右的电平。每个样本的代价为 O(`DictionarySize` · `order`)。它不是 `AdaptiveFilter`（没有权重向量）。例如，它可以把 Hénon 映射 `x(n+1) = 1 − 1.4 x(n)² + 0.3 x(n−1)` 的一步预测学习到约 −30 dB，而线性预测器停留在 +2 dB。

- `public KernelLmsFilter(int order, float mu = 0.5f, float kernelWidth = 1f, float quantizationSize = 0.1f, int maxDictionarySize = 2000)`
  - `order`: 嵌入维数。`mu`: 步长因子，通常为 0.1 … 1。`kernelWidth`: σ；宽度越小，滤波器能学到的细节越多，泛化也越慢。`quantizationSize`: 通常为 0.1σ … σ。
- `public float Process(float input)` – 当前字典的输出，不进行自适应；`public float Process(float input, float desired)` – 进行自适应，返回先验输出；`public float Process(float input, float desired, out float error)`；`public void ProcessAll(ReadOnlySpan<float> input, ReadOnlySpan<float> desired, Span<float> output, Span<float> error = default)`。做一步预测时，把下一个样本作为期望信号输入：`klms.Process(x[n], x[n + 1])`。
- `Order`、`DictionarySize`、`MaxDictionarySize`；`public void Reset()` 重新开始信号历史并保留字典；`public void ClearDictionary()` 会忘掉已经学到的所有内容。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LlncoshFilter 类

`LlncoshFilter` 是最小 lncosh（least-lncosh）滤波器：`w += mu · tanh(lambda · e) · x`，即代价函数 `ln(cosh(lambda · e)) / lambda` 的梯度步。误差较小时，它的行为类似 `LmsFilter`（步长为 `mu · lambda`），误差较大时则类似 `SignErrorLmsFilter`，这使它对脉冲噪声具有鲁棒性。

- `public LlncoshFilter(int order, float mu = 0.001f, float lambda = 1, float leakage = 0)`
  - `lambda`: 误差的尺度：远大于 `1 / lambda` 的误差会被当作离群点处理。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.LslLatticeFilter 类

`LslLatticeFilter` 是最小二乘格型滤波器（使用后验误差的递归最小二乘格型，联合过程形式；Haykin）：格型结构计算每一阶的精确指数加权最小二乘前向和后向预测，后向误差与期望信号的互相关构成的梯形（ladder）结构则给出期望信号的最小二乘估计。它求解的问题与 `RlsFilter` 相同，收敛情况也相同（输出和等效权重一致到约 1e-6，权重也与正规方程的精确解一致），但每个样本只需要 O(`stages`) 次运算，而不是 O(order²)，并且不需要矩阵。所有递推都以双精度进行。全零的回归向量（数字静音）与在 `RlsFilter` 中一样会被跳过，并且预测误差能量会被保持在输入能量的一个极小份额（1e-12）之上，因此常数或无噪声的正弦输入（其高阶误差会衰减到舍入噪声以下）不会使递推变成 NaN。初始能量 `initialEnergy` 的作用相当于 RLS 的正则化项 `1 / initCorrMatrix`，并随遗忘而衰减。其等效的横向滤波器有 `stages + 1` 个抽头。本类不提供快速横向滤波器（FTF）：它们在有限精度下数值不稳定，而本类可以稳定地给出同样的解。

- `public LslLatticeFilter(int stages, float lambda = 0.99f, float initialEnergy = 1e-2f)` – `lambda` 的取值范围为 (0, 1]。
- `public float Process(float input, float desired)` – 返回此样本之前的最小二乘解的先验输出；`public float Process(float input, float desired, out float error)`。
- `public float[] GetKernel()` – 等效横向滤波器 `y(n) = Σ w[i] · x(n−i)` 的权重 `w[i]`，即最后一个样本之后的最小二乘解。它们由最近 `stages` 个样本的反射系数重构而来：O(stages³)，用于检查和系统辨识，而不是每个样本都调用。
- `Stages`、`Order`（= `stages + 1`）、`public void Reset()`（从头重新开始滤波器）。它不是 `AdaptiveFilter`；它保存最近 `stages` 个样本的反射系数（2 · stages² 个值）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.MultichannelNlmsFilter 类

`MultichannelNlmsFilter` 根据多个输入通道估计一个期望信号，每个通道由各自的同阶 FIR 滤波器滤波：`y(n) = Σc Σk wc[k] · xc(n−k)`。所有通道的所有抽头通过同一次 NLMS 更新一起进行自适应，该更新按整个多通道回归向量的功率归一化：`wc[k] += μ · e · xc(n−k) / (ε + Σc Σk xc(n−k)²)`。典型用途是立体声 / 多通道回声消除（参考通道是扬声器信号）、多传感器噪声消除以及多输入单输出系统的辨识。无论输入电平如何，它在 0 &lt; mu &lt; 2 时都是稳定的；只有一个通道时它就是 `NlmsFilter`。强相关的通道（如立体声回声消除中的情形）会使问题病态、收敛变慢。

- `public MultichannelNlmsFilter(int channels, int order, float mu = 0.5f, float eps = 1e-3f)`
- `public float Process(ReadOnlySpan<float> inputs)` – 每个通道的一个样本，用当前抽头滤波（不进行自适应）；`public float Process(ReadOnlySpan<float> inputs, float desired)` – 进行自适应，返回先验输出；`public float Process(ReadOnlySpan<float> inputs, float desired, out float error)`。
- `public void ProcessAll(float[][] inputs, ReadOnlySpan<float> desired, Span<float> output, Span<float> error = default)` – `inputs` 的每个通道对应一个数组，长度都与 `desired` 相同。
- `Channels`、`Order`、`public float[] GetWeights(int channel)`（该通道抽头的副本）、`public void Init(ReadOnlySpan<float> weights)`（所有通道的抽头，一个通道接一个通道排列）、`public void Reset()`（重新开始历史，保留抽头）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.NssLmsFilter 类

`NssLmsFilter` 是归一化符号-符号 LMS：`w += mu / (eps + ‖x‖²) · sign(e) · sign(x)`，即步长除以回归向量功率的符号-符号 LMS（`SignLmsFilter`）。尽管名称如此，该滤波器**并不**与输入幅度无关：每个权重每个样本移动 `mu / (eps + ‖x‖²)`，即每个抽头约为 `mu / (order · input power)`，因此输入很大时滤波器会变慢，而输入非常小（低于 `sqrt(eps / order)`）时步长会变大。应取远小于输入在 `order` 个样本上的功率的 `eps`，并按权重的幅值选择 `mu`；输入幅度未知时应使用 `NlmsFilter`。它可以复现 padasip 的 `FilterNSSLMS` 的权重。

- `public NssLmsFilter(int order, float mu = 0.1f, float eps = 1e-3f, float leakage = 0)`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.OcNlmsFilter 类

`OcNlmsFilter` 是在线中心化 NLMS（online-centered NLMS，OCNLMS，Cejnek 和 Vrba）：在 NLMS 更新之前，回归向量和目标都先减去它们在最近 `memory` 个样本上的滑动均值，因此该滤波器与信号中（可能在漂移的）非零均值无关：`y = wᵀ(x − mₓ) + m_d`，`w += mu · e · (x − mₓ) / (eps + ‖x − mₓ‖²)`。`mₓ` 是 `memory` 个回归向量的均值，`m_d` 是位于当前样本之前的 `memory` 个期望样本的均值（在已见样本少于该数目时，均值取自可用的样本，而对于最开始的那个样本，均值为零）。延迟线回归向量的滑动均值就是输入在滞后 0 … order − 1 处的滑动平均，因此每个样本的代价为 O(order)。普通 NLMS 在输入带有很大的直流偏置时（单位方差输入上的偏置为 121）权重误差停留在约 −6 dB，而 `OcNlmsFilter` 可达 −72 dB；没有偏置时两者表现相同。`Kernel` 是权重向量 `w`；对于给定的回归向量，滤波器的输出还包含均值项，因此 `ApplyTo` 总是执行逐样本循环（其 `method` 参数被忽略）。

- `public OcNlmsFilter(int order, float mu = 0.1f, float eps = 1, int memory = 100)`
  - `memory`: 用于中心化的在前样本数，至少为 2：越长对恒定偏置的估计越准确，越短对漂移偏置的跟随越快。
- `public int Memory { get; }`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.PnlmsFilter 类

`PnlmsFilter` 是比例式 NLMS（proportionate NLMS，Duttweiler 2000）：每个抽头获得与其当前权重幅值成正比的步长，因此稀疏冲激响应（例如回声路径）中少数几个大抽头的收敛速度比 `NlmsFilter` 快得多（比例式算法起步更快，后期更慢）。`rho = 1` 时即为 NLMS。

- `public PnlmsFilter(int order, float mu = 0.5f, float rho = 0.01f, float delta = 0.01f, float eps = 1e-3f)`
  - `rho`: 每个抽头至少能获得的最大权重份额，取值范围为 (0, 1]。`delta`: 最大权重的下限，它使抽头在所有权重都接近零时也能开始自适应。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.QrdRlsFilter 类

`QrdRlsFilter` 是基于 QR 分解的 RLS：相关矩阵的 Cholesky 因子通过 Givens 旋转进行更新，权重通过回代求得。它求解的问题与 `RlsFilter` 相同（`lambda` 和 `initCorrMatrix` 也相同），但从不构造逆相关矩阵，因此对于病态（强有色）输入仍能保持数值稳定。每个样本的代价为 O(order²)。在启动瞬态过后（初始正则化在略有不同的时刻被遗忘），它与 `RlsFilter` 的结果一致，对任意的输入幅度也是如此。全零的回归向量（数字静音）会被跳过，因此静音间隙不会改动滤波器；因子中从未被激励的行不会衰减到 1e-100 以下（防止下溢）。权重是 `R w = p` 的解：`Init` / `Reset` 会向当前权重进行正则化，通过 `ChangeKernel` 从外部替换的权重会被采纳（保留该因子，并使其与这些权重相拟合）。

- `public QrdRlsFilter(int order, float lambda = 0.99f, float initCorrMatrix = 1e2f)`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignDataLmsFilter 类

`SignDataLmsFilter` 是符号数据（sign-data）LMS：`w += mu · e · sign(x)`。回归向量只通过其符号参与更新。

- `public SignDataLmsFilter(int order, float mu = 0.001f, float leakage = 0)`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SignErrorLmsFilter 类

`SignErrorLmsFilter` 是符号误差（sign-error）LMS：`w += mu · sign(e) · x`。更新量与误差的大小无关，这使该滤波器对期望信号中的脉冲噪声具有鲁棒性。

- `public SignErrorLmsFilter(int order, float mu = 0.001f, float leakage = 0)`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SinusoidalInterferenceCanceller 类

`SinusoidalInterferenceCanceller` 用于去除**已知**频率的正弦干扰（Widrow 自适应消除器）：干扰及其谐波被建模为已知频率的正弦和余弦之和，其幅度和相位未知且缓慢变化，由 LMS 滤波器估计并减去。它是消除工频（50 / 60 Hz）干扰的标准办法：陷波恰好窄到足以跟随干扰的幅度和相位即可（`K` 个谐波时 −3 dB 宽度约为 `mu / (2π K)` 周期 / 样本：`mu` = 0.02 且只有一个谐波时为 0.0032），频谱的其余部分不受影响（距陷波 0.05 周期 / 样本处为 0.1 dB）。幅度大约在 `2 K / mu` 个样本内收敛。滤波器运行期间可以更改频率。

- `public SinusoidalInterferenceCanceller(double frequency, int harmonics = 1, double mu = 0.02)`
  - `frequency`: 单位为周期 / 样本（以 Hz 为单位的频率除以采样率），取值范围为 (0, 0.5)。`harmonics`: 要消除的谐波个数（1 = 仅基波），所有谐波都必须低于 Nyquist 频率。`mu`: 归一化步长，0 &lt; mu &lt; 2：值越大，收敛和跟踪越快，但也会多去除干扰附近的信号成分。
- `public float Process(float input)`、`public float Process(float input, out float interference)`（被减去的估计值）、`public void ProcessAll(ReadOnlySpan<float> input, Span<float> output)`
- `public double Frequency { get; set; }`、`public int Harmonics { get; }`、`public double Amplitude(int harmonic)`（1 = 基波，单位与信号相同）、`public void Reset()`（忘掉幅度并重新启动参考振荡器）。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.SlidingWindowRlsFilter 类

`SlidingWindowRlsFilter` 是滑动窗口 RLS：每个已自适应的样本之后，权重都是仅在最近 `window` 个已自适应样本上的精确最小二乘解（矩形窗，没有指数遗忘）：`w = argmin Σ (d(i) − wᵀx(i))² + delta · ‖w − w₀‖²`。离开窗口的样本会再次从解中移除（秩一降阶更新，rank-one downdate），因此系统的变化恰好在 `window` 个样本之后被跟踪到，一串离群点一旦离开窗口就会完全消失，而 `RlsFilter` 的指数窗只会让它逐渐淡出。逆相关矩阵以双精度更新，每个样本 O(order²)，并存储最近 `window` 个回归向量和目标（`window · order` 个值）。降阶更新在数值上很微妙，因此每隔 `refreshInterval` 个样本会根据窗口重新计算矩阵和权重（一次 Cholesky 求解）；即使完全不刷新，经过 200 000 个样本之后，其解与精确的加窗解仍然一致到约 1e-7。`w₀` 是最近一次 `Init` 或 `Reset` 时的权重（新建的滤波器为零）：当窗口没有激励所有方向时，较小的正则化项 `delta` 会把解拉向它们。只有已自适应的样本才会进入窗口；冻结滤波（`Process(sample)`、`ProcessAllSamples`）既不改变权重，也不改变窗口。

- `public SlidingWindowRlsFilter(int order, int window, float delta = 1e-3f, int? refreshInterval = null)`
  - `window`: 窗口长度（样本数），至少为 `order`。`delta`: 正则化项，应取相对于回归向量在窗口上的能量而言较小的正值。`refreshInterval`: 每隔这么多个样本根据窗口重新计算一次（0 表示从不）；省略时为 `window`。
- `public int Window { get; }`

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VolterraNlmsFilter 类

`VolterraNlmsFilter` 是二阶 Volterra NLMS 滤波器：截断的 Volterra 级数，包含线性 FIR 部分和二次部分，`y(n) = Σᵢ h[i] · x(n−i) + Σ_{i≤j} q[i,j] · x(n−i) · x(n−j)`，因此它可以学习线性滤波器无法学习的弱非线性系统（扬声器和放大器失真、非线性信道）；在二次测试系统上，它的误差为 −136 dB，而线性 NLMS 为 −2 dB。该滤波器对其系数是线性的：两个部分都由 NLMS 算法自适应更新，各自按自己回归向量的功率归一化。一次自适应步之后，后验误差为 `e · (1 − mu − quadraticMu)`，因此该算法在 `mu + quadraticMu < 2` 时是稳定的。线性部分有 `Order` 个抽头（`Kernel`），二次部分使用最新的 `QuadraticOrder` 个样本，共有 `QuadraticOrder · (QuadraticOrder + 1) / 2` 个系数。二次回归向量是输入样本的乘积，因此它的功率取决于输入电平的 4 次方；对于近似恒定（直流）的输入，这两个部分无法区分。

- `public VolterraNlmsFilter(int order, int quadraticOrder, float mu = 0.3f, float quadraticMu = 0.3f, float eps = 1e-3f)`
  - `quadraticOrder`: 二次部分的记忆长度，取值范围为 1 … `order`。
- `public int QuadraticOrder { get; }`、`public float[] QuadraticKernel { get; }`（系数 `q[i, j]`（`i ≤ j`）的副本，逐行排列：(0,0)、(0,1)、…、(0,M−1)、(1,1)、…）、`public int QuadraticIndex(int i, int j)`（`x(n−i)·x(n−j)` 在 `QuadraticKernel` 中的位置；两个下标的顺序无关紧要）、`public void InitQuadratic(ReadOnlySpan<float> weights)`。
- 二次系数是输出的一部分，但继承而来的 `Tf` 和频率响应只描述线性部分。`Reset` 和 `Init(float[])` 不会改动二次系数（请使用 `InitQuadratic`），并且 `ApplyTo` 总是执行逐样本循环。

## Vorcyc.Mathematics.SignalProcessing.Filters.Adaptive.VssLmsFilter 类

`VssLmsFilter` 是 Kwong 和 Johnston 提出的变步长（variable step-size）LMS：步长跟随瞬时误差功率，`mu(n+1) = alpha · mu(n) + gamma · e(n)²`，并被限制在 [`muMin`, `muMax`] 之内。误差大时步长大（收敛快），误差小时步长小（失调量低）。`Mu` 返回当前步长。

- `public VssLmsFilter(int order, float? mu = null, float alpha = 0.97f, float gamma = 4.8e-4f, float? muMin = null, float? muMax = null, float leakage = 0)`
  - `mu`: 初始步长，省略时为 `muMax / 2`。`muMax`: 省略时为 `0.1 / order`（单位输入功率）；它必须远小于 `2 / (order · input power)`。`muMin`: 省略时为 `muMax / 10`。
- `public float Mu { get; }`

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Base 命名空间。

## Vorcyc.Mathematics.SignalProcessing.Filters.Base.FilterChain 类

Vorcyc.Mathematics.SignalProcessing.Filters.Base.FilterChain 是一个用于实现顺序连接滤波器链的类。

### 属性

#### 1. Filters
- `private readonly List<IOnlineFilter> _filters`
  - 获取或设置滤波器链中的滤波器列表。

### 方法

#### 1. 构造函数
- `public FilterChain(IEnumerable<IOnlineFilter> filters = null)`
  - 从在线滤波器集合构造 FilterChain 实例。
  - 参数:
    - `filters`: 在线滤波器集合，默认为空。

- `public FilterChain(IEnumerable<TransferFunction> tfs)`
  - 从传递函数集合（例如，SOS 段）构造 FilterChain 实例。此构造函数在内部创建 IirFilter 对象。
  - 参数:
    - `tfs`: 传递函数集合。

#### 2. Add
- `public void Add(IOnlineFilter filter)`
  - 将滤波器添加到链中。
  - 参数:
    - `filter`: 在线滤波器。

#### 3. Insert
- `public void Insert(int index, IOnlineFilter filter)`
  - 在链中指定索引处插入滤波器。
  - 参数:
    - `index`: 滤波器在链中的索引。
    - `filter`: 在线滤波器。

#### 4. RemoveAt
- `public void RemoveAt(int index)`
  - 从链中移除指定索引处的滤波器。
  - 参数:
    - `index`: 滤波器在链中的索引。

#### 5. Process
- `public float Process(float sample)`
  - 通过滤波器链处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 6. Reset
- `public void Reset()`
  - 重置链中的所有滤波器。

#### 7. ApplyTo
- `public DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

### 代码示例
以下是一个使用 FilterChain 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Base;

public class FilterChainExample
{
    public static void Main()
    {
        // 创建一些示例滤波器
        IOnlineFilter filter1 = new LowPassFilter(0.5f);
        IOnlineFilter filter2 = new HighPassFilter(0.2f);

        // 创建 FilterChain 实例并添加滤波器
        FilterChain filterChain = new FilterChain();
        filterChain.Add(filter1);
        filterChain.Add(filter2);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filterChain.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 重置滤波器链
        filterChain.Reset();
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Base.FirFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Base.FirFilter 是一个用于实现有限脉冲响应（Finite Impulse Response, FIR）滤波器的类。

### 属性

#### 1. Kernel
- `public float[] Kernel`
  - 获取滤波器核（脉冲响应）的副本。

#### 2. Tf
- `public override TransferFunction Tf { get; protected set; }`
  - 获取或设置滤波器的传递函数。

#### 3. KernelSizeForBlockConvolution
- `public int KernelSizeForBlockConvolution { get; set; } = 64`
  - 获取或设置在自动模式下切换到重叠保存算法的最小核长度。

### 方法

#### 1. 构造函数
- `public FirFilter(IEnumerable<float> kernel)`
  - 从给定的核构造 FirFilter 实例。
  - 参数:
    - `kernel`: FIR 滤波器核。

- `public FirFilter(IEnumerable<double> kernel)`
  - 从 64 位核构造 FirFilter 实例。
  - 参数:
    - `kernel`: FIR 滤波器核。

- `public FirFilter(TransferFunction tf)`
  - 从传递函数构造 FirFilter 实例。
  - 参数:
    - `tf`: 传递函数。

#### 2. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 3. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. ProcessAllSamples
- `public float[] ProcessAllSamples(float[] samples)`
  - 处理所有样本。
  - 参数:
    - `samples`: 样本数组。
  - 返回值: 处理后的样本数组。

- `public float[] ProcessAllSamples(Span<float> samples)`
  - 处理所有样本。
  - 参数:
    - `samples`: 样本数组。
  - 返回值: 处理后的样本数组。

#### 5. ApplyFilterDirectly
- `protected DiscreteSignal ApplyFilterDirectly(DiscreteSignal signal)`
  - 直接应用滤波器。
  - 参数:
    - `signal`: 输入信号。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 6. ChangeKernel
- `public void ChangeKernel(float[] kernel)`
  - 更改滤波器核（长度必须与当前长度相同，否则调用被忽略）。`Tf` 描述新的核。
  - 参数:
    - `kernel`: 新的核。

#### 7. Reset
- `public override void Reset()`
  - 重置滤波器。

#### 8. 运算符重载
- `public static FirFilter operator *(FirFilter filter1, FirFilter filter2)`
  - 创建两个 FIR 滤波器的串联连接。
  - 参数:
    - `filter1`: 第一个 FIR 滤波器。
    - `filter2`: 第二个 FIR 滤波器。
  - 返回值: 串联连接的 FIR 滤波器。

- `public static IirFilter operator *(FirFilter filter1, IirFilter filter2)`
  - 创建 FIR 滤波器和 IIR 滤波器的串联连接。
  - 参数:
    - `filter1`: FIR 滤波器。
    - `filter2`: IIR 滤波器。
  - 返回值: 串联连接的 IIR 滤波器。

- `public static FirFilter operator +(FirFilter filter1, FirFilter filter2)`
  - 创建两个 FIR 滤波器的并联连接。
  - 参数:
    - `filter1`: 第一个 FIR 滤波器。
    - `filter2`: 第二个 FIR 滤波器。
  - 返回值: 并联连接的 FIR 滤波器。

- `public static IirFilter operator +(FirFilter filter1, IirFilter filter2)`
  - 创建 FIR 滤波器和 IIR 滤波器的并联连接。
  - 参数:
    - `filter1`: FIR 滤波器。
    - `filter2`: IIR 滤波器。
  - 返回值: 并联连接的 IIR 滤波器。

### 代码示例
以下是一个使用 FirFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Base;

public class FirFilterExample
{
    public static void Main()
    {
        // 定义滤波器核
        float[] kernel = { 0.2f, 0.2f, 0.2f, 0.2f, 0.2f };

        // 创建 FirFilter 实例
        FirFilter filter = new FirFilter(kernel);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 重置滤波器
        filter.Reset();
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Base.IirFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Base.IirFilter 是一个用于实现无限脉冲响应（Infinite Impulse Response, IIR）滤波器的类。

### 属性

#### 1. Tf
- `public override TransferFunction Tf { get; protected set; }`
  - 获取或设置滤波器的传递函数。

#### 2. DefaultImpulseResponseLength
- `public int DefaultImpulseResponseLength { get; set; } = 512`
  - 获取或设置截断脉冲响应的默认长度。

### 方法

#### 1. 构造函数
- `public IirFilter(IEnumerable<float> b, IEnumerable<float> a)`
  - 从分子和分母系数构造 IirFilter 实例。
  - 参数:
    - `b`: 传递函数的分子系数。
    - `a`: 传递函数的分母系数。

- `public IirFilter(IEnumerable<double> b, IEnumerable<double> a)`
  - 从 64 位分子和分母系数构造 IirFilter 实例。
  - 参数:
    - `b`: 传递函数的分子系数。
    - `a`: 传递函数的分母系数。

- `public IirFilter(TransferFunction tf)`
  - 从传递函数构造 IirFilter 实例。
  - 参数:
    - `tf`: 传递函数。

#### 2. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 3. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. ApplyFilterDirectly
- `protected DiscreteSignal ApplyFilterDirectly(DiscreteSignal signal)`
  - 直接应用滤波器。
  - 参数:
    - `signal`: 输入信号。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 5. ChangeNumeratorCoeffs
- `public void ChangeNumeratorCoeffs(float[] b)`
  - 更改滤波器的分子系数（长度必须与当前长度相同，否则调用被忽略）。`Tf` 描述新的系数。
  - 参数:
    - `b`: 新的分子系数。

#### 6. ChangeDenominatorCoeffs
- `public void ChangeDenominatorCoeffs(float[] a)`
  - 更改滤波器的分母系数（长度必须与当前长度相同，否则调用被忽略）。`Tf` 描述新的系数。
  - 参数:
    - `a`: 新的分母系数。

#### 7. Change
- `public void Change(TransferFunction tf)`
  - 更改滤波器的传递函数：每一部分在其长度与当前长度相同时才被应用。两部分都被应用时 `Tf` 变为 `tf`；只应用了一部分时，`Tf` 描述正在运行的系数。
  - 参数:
    - `tf`: 新的传递函数。

#### 8. Reset
- `public override void Reset()`
  - 重置滤波器。

#### 9. Normalize
- `public void Normalize()`
  - 归一化传递函数（将所有滤波器系数除以传递函数分母的第一个系数）。

#### 10. 运算符重载
- `public static IirFilter operator *(IirFilter filter1, LtiFilter filter2)`
  - 创建 IIR 滤波器和任意 LTI 滤波器的串联连接。
  - 参数:
    - `filter1`: IIR 滤波器。
    - `filter2`: LTI 滤波器。
  - 返回值: 串联连接的 IIR 滤波器。

- `public static IirFilter operator +(IirFilter filter1, LtiFilter filter2)`
  - 创建 IIR 滤波器和任意 LTI 滤波器的并联连接。
  - 参数:
    - `filter1`: IIR 滤波器。
    - `filter2`: LTI 滤波器。
  - 返回值: 并联连接的 IIR 滤波器。

### 代码示例
以下是一个使用 IirFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Base;

public class IirFilterExample
{
    public static void Main()
    {
        // 定义滤波器的分子和分母系数
        float[] b = { 0.2f, 0.2f, 0.2f, 0.2f, 0.2f };
        float[] a = { 1.0f, -0.5f, 0.25f, -0.125f, 0.0625f };

        // 创建 IirFilter 实例
        IirFilter filter = new IirFilter(b, a);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 重置滤波器
        filter.Reset();
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Base.StereoFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Base.StereoFilter 是一个用于处理交错立体声缓冲区数据的滤波器类。StereoFilter 包含两个独立的滤波器：一个用于左声道信号，另一个用于右声道信号。

### 属性

#### 1. FilterLeft
- `private readonly IOnlineFilter _filterLeft`
  - 获取或设置左声道信号的滤波器。

#### 2. FilterRight
- `private readonly IOnlineFilter _filterRight`
  - 获取或设置右声道信号的滤波器。

#### 3. IsRight
- `private bool _isRight`
  - 内部标志，用于在左声道和右声道之间切换。

### 方法

#### 1. 构造函数
- `public StereoFilter(IOnlineFilter filterLeft, IOnlineFilter filterRight)`
  - 从两个独立的滤波器构造 StereoFilter 实例。
  - 参数:
    - `filterLeft`: 左声道信号的滤波器。
    - `filterRight`: 右声道信号的滤波器。

#### 2. Process
- `public float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 3. Reset
- `public void Reset()`
  - 重置滤波器。

#### 4. ApplyTo
- `public DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

### 代码示例
以下是一个使用 StereoFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Base;

public class StereoFilterExample
{
    public static void Main()
    {
        // 创建一些示例滤波器
        IOnlineFilter filterLeft = new LowPassFilter(0.5f);
        IOnlineFilter filterRight = new HighPassFilter(0.2f);

        // 创建 StereoFilter 实例
        StereoFilter stereoFilter = new StereoFilter(filterLeft, filterRight);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = stereoFilter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 重置滤波器
        stereoFilter.Reset();
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Base.TransferFunction 类

Vorcyc.Mathematics.SignalProcessing.Filters.Base.TransferFunction 是一个用于表示线性时不变（LTI）滤波器传递函数的类。

### 属性

#### 1. Numerator
- `public float[] Numerator { get; protected set; }`
  - 获取传递函数的分子。

#### 2. Denominator
- `public float[] Denominator { get; protected set; }`
  - 获取传递函数的分母。

#### 3. CalculateZpIterations
- `public int CalculateZpIterations { get; set; } = VMath.PolyRootsIterations`
  - 获取或设置计算零点/极点（多项式根）的最大迭代次数。默认值为 25000。

#### 4. Zeros
- `public ComplexFp32[] Zeros => _zeros ?? TfToZp(Numerator, CalculateZpIterations)`
  - 获取零点（'z' 在 'zpk' 表示法中）。

#### 5. Poles
- `public ComplexFp32[] Poles => _poles ?? TfToZp(Denominator, CalculateZpIterations)`
  - 获取极点（'p' 在 'zpk' 表示法中）。

#### 6. Gain
- `public float Gain => Numerator[0]`
  - 获取增益（'k' 在 'zpk' 表示法中）。

#### 7. StateSpace
- `public StateSpace StateSpace { get; }`
  - 获取状态空间表示。

#### 8. Zi
- `public float[] Zi { get; }`
  - 获取与阶跃响应的稳态对应的初始状态。

### 方法

#### 1. 构造函数
- `public TransferFunction(float[] numerator, float[] denominator = null)`
  - 从分子和分母构造 TransferFunction 实例。
  - 参数:
    - `numerator`: 传递函数的分子。
    - `denominator`: 传递函数的分母，默认为 `[1.0f]`。

- `public TransferFunction(ComplexFp32[] zeros, ComplexFp32[] poles, float gain = 1)`
  - 从零点、极点和增益构造 TransferFunction 实例。
  - 参数:
    - `zeros`: 零点。
    - `poles`: 极点。
    - `gain`: 增益，默认为 1。

- `public TransferFunction(ComplexDiscreteSignalFp32 zeros, ComplexDiscreteSignalFp32 poles, float gain = 1)`
  - 从零点、极点和增益构造 TransferFunction 实例。
  - 参数:
    - `zeros`: 零点。
    - `poles`: 极点。
    - `gain`: 增益，默认为 1。

- `public TransferFunction(StateSpace stateSpace)`
  - 从状态空间表示构造 TransferFunction 实例。
  - 参数:
    - `stateSpace`: 状态空间表示。

#### 2. ImpulseResponse
- `public float[] ImpulseResponse(int length = 512)`
  - 计算给定长度的脉冲响应。
  - 参数:
    - `length`: 脉冲响应的长度。
  - 返回值: 脉冲响应数组。

#### 3. FrequencyResponse
- `public ComplexDiscreteSignalFp32 FrequencyResponse(int length = 512)`
  - 计算给定长度的频率响应。
  - 参数:
    - `length`: 频率响应的长度。
  - 返回值: 频率响应的 `ComplexDiscreteSignalFp32` 对象。

#### 4. GroupDelay
- `public float[] GroupDelay(int length = 512)`
  - 计算给定长度的群延迟。
  - 参数:
    - `length`: 群延迟数组的长度。
  - 返回值: 群延迟数组。

#### 5. PhaseDelay
- `public float[] PhaseDelay(int length = 512)`
  - 计算给定长度的相位延迟。
  - 参数:
    - `length`: 相位延迟数组的长度。
  - 返回值: 相位延迟数组。

#### 6. NormalizeAt
- `public void NormalizeAt(float freq)`
  - 在给定频率处归一化频率响应（将分子归一化以将频率响应映射到 [0, 1]）。增益取自存储的系数；当传递函数由零点和极点创建、而展开后的系数与它们在该频率处的差异超过 1 dB（单精度下窄带或高阶设计会在舍入中丢失响应）时，改用零点和极点的增益，因此结果不会是 NaN。
  - 参数:
    - `freq`: 频率（弧度）。
  - 当该频率处的响应为零、无穷或未定义时抛出 `InvalidOperationException`（传递函数保持不变）；`freq` 不是有限数时抛出 `ArgumentOutOfRangeException`。

#### 7. Normalize
- `public void Normalize()`
  - 归一化分子和分母（将它们除以分母的第一个系数）。

#### 8. 运算符重载
- `public static TransferFunction operator *(TransferFunction tf1, TransferFunction tf2)`
  - 创建两个传递函数的串联连接。
  - 参数:
    - `tf1`: 第一个传递函数。
    - `tf2`: 第二个传递函数。
  - 返回值: 串联连接的传递函数。

- `public static TransferFunction operator +(TransferFunction tf1, TransferFunction tf2)`
  - 创建两个传递函数的并联连接。
  - 参数:
    - `tf1`: 第一个传递函数。
    - `tf2`: 第二个传递函数。
  - 返回值: 并联连接的传递函数。

#### 9. FromCsv
- `public static TransferFunction FromCsv(Stream stream, char delimiter = ',')`
  - 从 CSV 流加载传递函数的分子和分母。
  - 参数:
    - `stream`: 输入流。
    - `delimiter`: 分隔符，默认为 `,`。
  - 返回值: `TransferFunction` 实例。

#### 10. ToCsv
- `public void ToCsv(Stream stream, char delimiter = ',')`
  - 将传递函数的分子和分母序列化到 CSV 流。
  - 参数:
    - `stream`: 输出流。
    - `delimiter`: 分隔符，默认为 `,`。

### 代码示例
以下是一个使用 TransferFunction 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Base;

public class TransferFunctionExample
{
    public static void Main()
    {
        // 定义传递函数的分子和分母
        float[] numerator = { 0.2f, 0.2f, 0.2f, 0.2f, 0.2f };
        float[] denominator = { 1.0f, -0.5f, 0.25f, -0.125f, 0.0625f };

        // 创建 TransferFunction 实例
        TransferFunction tf = new TransferFunction(numerator, denominator);

        // 计算脉冲响应
        float[] impulseResponse = tf.ImpulseResponse();
        Console.WriteLine("Impulse Response:");
        foreach (var value in impulseResponse)
        {
            Console.WriteLine(value);
        }

        // 计算频率响应
        var frequencyResponse = tf.FrequencyResponse();
        Console.WriteLine("Frequency Response:");
        foreach (var value in frequencyResponse.Real)
        {
            Console.WriteLine(value);
        }

        // 计算群延迟
        float[] groupDelay = tf.GroupDelay();
        Console.WriteLine("Group Delay:");
        foreach (var value in groupDelay)
        {
            Console.WriteLine(value);
        }

        // 计算相位延迟
        float[] phaseDelay = tf.PhaseDelay();
        Console.WriteLine("Phase Delay:");
        foreach (var value in phaseDelay)
        {
            Console.WriteLine(value);
        }

        // 归一化传递函数
        tf.Normalize();
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Base.ZiFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Base.ZiFilter 是一个基于状态向量实现的 LTI 滤波器的特殊实现。ZiFilter 允许设置初始状态（滤波器延迟的初始条件），并提供零相位滤波的附加方法。

### 属性

#### 1. Zi
- `public float[] Zi => _zi`
  - 获取状态向量。

#### 2. Tf
- `public override TransferFunction Tf { get; protected set; }`
  - 获取或设置滤波器的传递函数。

### 方法

#### 1. 构造函数
- `public ZiFilter(IEnumerable<float> b, IEnumerable<float> a)`
  - 从分子和分母构造 ZiFilter 实例。
  - 参数:
    - `b`: 传递函数的分子。
    - `a`: 传递函数的分母。

- `public ZiFilter(IEnumerable<double> b, IEnumerable<double> a)`
  - 从 64 位分子和分母构造 ZiFilter 实例。
  - 参数:
    - `b`: 传递函数的分子。
    - `a`: 传递函数的分母。

- `public ZiFilter(TransferFunction tf)`
  - 从传递函数构造 ZiFilter 实例。
  - 参数:
    - `tf`: 传递函数。

#### 2. Init
- `public virtual void Init(float[] zi)`
  - 使用初始条件初始化滤波器。
  - 参数:
    - `zi`: 初始条件向量。

- `public virtual void Init(double[] zi)`
  - 使用初始条件初始化滤波器。
  - 参数:
    - `zi`: 初始条件向量。

#### 3. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. ZeroPhase
- `public DiscreteSignal ZeroPhase(DiscreteSignal signal, int padLength = 0)`
  - 执行零相位滤波。
  - 参数:
    - `signal`: 输入信号。
    - `padLength`: 在应用滤波器之前在两端扩展信号的元素数量。默认值为 3 * (max{len(numerator), len(denominator)} - 1)。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 5. ChangeNumeratorCoeffs
- `public void ChangeNumeratorCoeffs(float[] b)`
  - 更改滤波器的分子系数（长度必须与当前长度相同，否则调用被忽略）。`Tf` 描述新的系数。
  - 参数:
    - `b`: 新的分子系数。

#### 6. ChangeDenominatorCoeffs
- `public void ChangeDenominatorCoeffs(float[] a)`
  - 更改滤波器的分母系数（长度必须与当前长度相同，否则调用被忽略）。`Tf` 描述新的系数。
  - 参数:
    - `a`: 新的分母系数。

#### 7. Change
- `public void Change(TransferFunction tf)`
  - 更改滤波器的传递函数。`tf` 中较短的一部分会像构造函数那样用零补齐；阶数高于滤波器的传递函数会被忽略。`Tf` 变为 `tf`。
  - 参数:
    - `tf`: 新的传递函数。

#### 8. Reset
- `public override void Reset()`
  - 重置滤波器。

#### 9. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

### 代码示例
以下是一个使用 ZiFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Base;

public class ZiFilterExample
{
    public static void Main()
    {
        // 定义滤波器的分子和分母系数
        float[] b = { 0.2f, 0.2f, 0.2f, 0.2f, 0.2f };
        float[] a = { 1.0f, -0.5f, 0.25f, -0.125f, 0.0625f };

        // 创建 ZiFilter 实例
        ZiFilter filter = new ZiFilter(b, a);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 执行零相位滤波
        var signal = new DiscreteSignal(44100, inputSignal);
        var zeroPhaseSignal = filter.ZeroPhase(signal);
        Console.WriteLine("Zero Phase Filtered Signal:");
        foreach (var sample in zeroPhaseSignal.Samples)
        {
            Console.WriteLine(sample);
        }

        // 重置滤波器
        filter.Reset();
    }
}
```
---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Bassel 命名空间。

**频率与阶数。** 下面各参数表中凡对截止频率写作“范围 [0..0.5]”之处，实际范围都是开区间 (0, 0.5)：端点 0 和 0.5、NaN 以及无穷大会抛出 `ArgumentException`。`order` 必须至少为 1（`ArgumentOutOfRangeException`；过去 0 阶会得到退化的滤波器，负阶数会抛出无关的异常）。带通设计用两根之积计算每对极点的第二个根，因此 0.001..0.49 这样的宽频带在单精度下也不会损失精度。`Change(...)` 先做设计：设计被拒绝时，滤波器及其属性（`Frequency`、`Ripple` 等）保持原样。

## Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.BandPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.BandPassFilter 是一个用于实现带通贝塞尔滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. Order
- `public int Order => (_a.Length - 1) / 2`
  - 获取滤波器阶数。

### 方法

#### 1. 构造函数
- `public BandPassFilter(float frequencyLow, float frequencyHigh, int order)`
  - 构造具有给定阶数和截止频率的 BandPassFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 生成的 `TransferFunction` 对象。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 BandPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Bessel;

public class BandPassFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率和滤波器阶数
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;

        // 创建 BandPassFilter 实例
        BandPassFilter filter = new BandPassFilter(frequencyLow, frequencyHigh, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率
        filter.Change(0.2f, 0.4f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.BandStopFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.BandStopFilter 是一个用于实现带阻贝塞尔滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. Order
- `public int Order => (_a.Length - 1) / 2`
  - 获取滤波器阶数。

### 方法

#### 1. 构造函数
- `public BandStopFilter(float frequencyLow, float frequencyHigh, int order)`
  - 构造具有给定阶数和截止频率的 BandStopFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 生成的 `TransferFunction` 对象。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 BandStopFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Bessel;

public class BandStopFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率和滤波器阶数
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;

        // 创建 BandStopFilter 实例
        BandStopFilter filter = new BandStopFilter(frequencyLow, frequencyHigh, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率
        filter.Change(0.2f, 0.4f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.HighPassFilter 是一个用于实现高通贝塞尔滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. Order
- `public int Order => _a.Length - 1`
  - 获取滤波器阶数。

### 方法

#### 1. 构造函数
- `public HighPassFilter(float frequency, int order)`
  - 构造具有给定阶数和截止频率的 HighPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 生成的 `TransferFunction` 对象。

#### 3. Change
- `public void Change(float frequency)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 HighPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Bessel;

public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率和滤波器阶数
        float frequency = 0.2f;
        int order = 4;

        // 创建 HighPassFilter 实例
        HighPassFilter filter = new HighPassFilter(frequency, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率
        filter.Change(0.3f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.LowPassFilter 是一个用于实现低通贝塞尔滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. Order
- `public int Order => _a.Length - 1`
  - 获取滤波器阶数。

### 方法

#### 1. 构造函数
- `public LowPassFilter(float frequency, int order)`
  - 构造具有给定阶数和截止频率的 LowPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 生成的 `TransferFunction` 对象。

#### 3. Change
- `public void Change(float frequency)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 LowPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Bessel;

public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率和滤波器阶数
        float frequency = 0.2f;
        int order = 4;

        // 创建 LowPassFilter 实例
        LowPassFilter filter = new LowPassFilter(frequency, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率
        filter.Change(0.3f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.PrototypeBessel 类

Vorcyc.Mathematics.SignalProcessing.Filters.Bessel.PrototypeBessel 是一个用于生成贝塞尔滤波器原型的静态类。

### 方法

#### 1. Reverse
- `public static float Reverse(int k, int n)`
  - 获取 n 阶贝塞尔多项式的第 k 个系数。
  - 参数:
    - `k`: 系数的索引。
    - `n`: 贝塞尔多项式的阶数。
  - 返回值: 第 k 个系数。

#### 2. Poles
- `public static ComplexFp32[] Poles(int order)`
  - 计算给定阶数的贝塞尔滤波器的模拟极点。
  - 参数:
    - `order`: 滤波器阶数。
  - 返回值: 极点数组。

### 代码示例
以下是一个使用 PrototypeBessel 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Bessel;

public class PrototypeBesselExample
{
    public static void Main()
    {
        // 定义贝塞尔多项式的阶数
        int order = 4;

        // 获取贝塞尔多项式的系数
        for (int k = 0; k <= order; k++)
        {
            float coefficient = PrototypeBessel.Reverse(k, order);
            Console.WriteLine($"Coefficient k={k}, n={order}: {coefficient}");
        }

        // 计算贝塞尔滤波器的极点
        var poles = PrototypeBessel.Poles(order);
        Console.WriteLine("Poles:");
        foreach (var pole in poles)
        {
            Console.WriteLine(pole);
        }
    }
}
```

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad 命名空间。

## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.AllPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.AllPassFilter 是一个用于实现双二阶全通滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取中心频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

### 方法

#### 1. 构造函数
- `public AllPassFilter(float frequency, float q = 1)`
  - 构造 AllPassFilter 实例。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子。

#### 3. Change
- `public void Change(float frequency, float q = 1)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

### 代码示例
以下是一个使用 AllPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class AllPassFilterExample
{
    public static void Main()
    {
        // 定义中心频率和 Q 因子
        float frequency = 0.2f;
        float q = 1.0f;

        // 创建 AllPassFilter 实例
        AllPassFilter filter = new AllPassFilter(frequency, q);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的中心频率和 Q 因子
        filter.Change(0.3f, 0.8f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.BandPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.BandPassFilter 是一个用于实现双二阶带通滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取中心频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

### 方法

#### 1. BandPassFilter
- `public BandPassFilter(float frequency, float q = 1)`
  - 构造 BandPassFilter 实例。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子。

#### 3. Change
- `public void Change(float frequency, float q = 1)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

### 代码示例
以下是一个使用 BandPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;
public class BandPassFilterExample
{
    public static void Main()
    {
        // 定义中心频率和 Q 因子
        float frequency = 0.2f;
        float q = 1.0f;

        // 创建 BandPassFilter 实例
        BandPassFilter filter = new BandPassFilter(frequency, q);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的中心频率和 Q 因子
        filter.Change(0.3f, 0.8f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.BiQuadFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.BiQuadFilter 是一个用于实现双二阶 IIR 滤波器的类。

### 属性

无公开属性。

### 方法

#### 1. 构造函数
- `protected BiQuadFilter()`
  - 构造一个默认的 BiQuadFilter 实例，使用默认系数。

- `public BiQuadFilter(float b0, float b1, float b2, float a0, float a1, float a2)`
  - 从滤波器系数（分子 {B0, B1, B2} 和分母 {A0, A1, A2}）构造 BiQuadFilter 实例。
  - 参数:
    - `b0`: B0 系数。
    - `b1`: B1 系数。
    - `b2`: B2 系数。
    - `a0`: A0 系数。
    - `a1`: A1 系数。
    - `a2`: A2 系数。

#### 2. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 3. Reset
- `public override void Reset()`
  - 重置滤波器。

#### 4. Change
- `public void Change(float b0, float b1, float b2, float a0, float a1, float a2)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `b0`: B0 系数。
    - `b1`: B1 系数。
    - `b2`: B2 系数。
    - `a0`: A0 系数。
    - `a1`: A1 系数。
    - `a2`: A2 系数。

### 代码示例
以下是一个使用 BiQuadFilter 类中多个方法的示例，并在示例中加入了注释：
```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class BiQuadFilterExample
{
    public static void Main()
    {
        // 定义滤波器的分子和分母系数
        float b0 = 0.2f;
        float b1 = 0.2f;
        float b2 = 0.2f;
        float a0 = 1.0f;
        float a1 = -0.5f;
        float a2 = 0.25f;

        // 创建 BiQuadFilter 实例
        BiQuadFilter filter = new BiQuadFilter(b0, b1, b2, a0, a1, a2);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的系数
        filter.Change(0.3f, 0.3f, 0.3f, 1.0f, -0.4f, 0.2f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }

        // 重置滤波器
        filter.Reset();
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.HighPassFilter 是一个用于实现双二阶高通滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取截止频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

### 方法

#### 1. 构造函数
- `public HighPassFilter(float frequency, float q = 1)`
  - 构造 HighPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `q`: Q 因子。

#### 3. Change
- `public void Change(float frequency, float q = 1)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

### 代码示例
以下是一个使用 HighPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率和 Q 因子
        float frequency = 0.2f;
        float q = 1.0f;

        // 创建 HighPassFilter 实例
        HighPassFilter filter = new HighPassFilter(frequency, q);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率和 Q 因子
        filter.Change(0.3f, 0.8f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.HighShelfFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.HighShelfFilter 是一个用于实现双二阶高架滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取架频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

#### 3. Gain
- `public float Gain { get; protected set; }`
  - 获取增益（以 dB 为单位）。

### 方法

#### 1. 构造函数
- `public HighShelfFilter(float frequency, float q = 1, float gain = 1.0f)`
  - 构造 HighShelfFilter 实例。
  - 参数:
    - `frequency`: 归一化架频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。
    - `gain`: 增益（以 dB 为单位），默认为 1.0f。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q, float gain)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化架频率，范围 [0..0.5]。
    - `q`: Q 因子。
    - `gain`: 增益（以 dB 为单位）。

#### 3. Change
- `public void Change(float frequency, float q = 1, float gain = 1.0f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化架频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。
    - `gain`: 增益（以 dB 为单位），默认为 1.0f。

### 代码示例
以下是一个使用 HighShelfFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class HighShelfFilterExample
{
    public static void Main()
    {
        // 定义架频率、Q 因子和增益
        float frequency = 0.2f;
        float q = 1.0f;
        float gain = 3.0f;

        // 创建 HighShelfFilter 实例
        HighShelfFilter filter = new HighShelfFilter(frequency, q, gain);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的架频率、Q 因子和增益
        filter.Change(0.3f, 0.8f, 6.0f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.LowPassFilter 是一个用于实现双二阶低通滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取截止频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

### 方法

#### 1. 构造函数
- `public LowPassFilter(float frequency, float q = 1)`
  - 构造 LowPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `q`: Q 因子。

#### 3. Change
- `public void Change(float frequency, float q = 1)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

### 代码示例
以下是一个使用 LowPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率和 Q 因子
        float frequency = 0.2f;
        float q = 1.0f;

        // 创建 LowPassFilter 实例
        LowPassFilter filter = new LowPassFilter(frequency, q);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率和 Q 因子
        filter.Change(0.3f, 0.8f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.LowShelfFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.LowShelfFilter 是一个用于实现双二阶低架滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取架频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

#### 3. Gain
- `public float Gain { get; protected set; }`
  - 获取增益（以 dB 为单位）。

### 方法

#### 1. 构造函数
- `public LowShelfFilter(float frequency, float q = 1, float gain = 1.0f)`
  - 构造 LowShelfFilter 实例。
  - 参数:
    - `frequency`: 归一化架频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。
    - `gain`: 增益（以 dB 为单位），默认为 1.0f。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q, float gain)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化架频率，范围 [0..0.5]。
    - `q`: Q 因子。
    - `gain`: 增益（以 dB 为单位）。

#### 3. Change
- `public void Change(float frequency, float q = 1, float gain = 1.0f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化架频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。
    - `gain`: 增益（以 dB 为单位），默认为 1.0f。

### 代码示例
以下是一个使用 LowShelfFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class LowShelfFilterExample
{
    public static void Main()
    {
        // 定义架频率、Q 因子和增益
        float frequency = 0.2f;
        float q = 1.0f;
        float gain = 3.0f;

        // 创建 LowShelfFilter 实例
        LowShelfFilter filter = new LowShelfFilter(frequency, q, gain);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的架频率、Q 因子和增益
        filter.Change(0.3f, 0.8f, 6.0f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.NotchFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.NotchFilter 是一个用于实现双二阶陷波滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取中心频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

### 方法

#### 1. NotchFilter
- `public NotchFilter(float frequency, float q = 1)`
  - 构造 NotchFilter 实例。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子。

#### 3. Change
- `public void Change(float frequency, float q = 1)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。

### 代码示例
以下是一个使用 NotchFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class NotchFilterExample
{
    public static void Main()
    {
        // 定义中心频率和 Q 因子
        float frequency = 0.2f;
        float q = 1.0f;

        // 创建 NotchFilter 实例
        NotchFilter filter = new NotchFilter(frequency, q);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的中心频率和 Q 因子
        filter.Change(0.3f, 0.8f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.PeakFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad.PeakFilter 是一个用于实现双二阶峰值均衡滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取中心频率。

#### 2. Q
- `public float Q { get; protected set; }`
  - 获取 Q 因子。

#### 3. Gain
- `public float Gain { get; protected set; }`
  - 获取增益（以 dB 为单位）。

### 方法

#### 1. PeakFilter
- `public PeakFilter(float frequency, float q = 1, float gain = 1.0f)`
  - 构造 PeakFilter 实例。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。
    - `gain`: 增益（以 dB 为单位），默认为 1.0f。

#### 2. SetCoefficients
- `private void SetCoefficients(float frequency, float q, float gain)`
  - 设置滤波器系数。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子。
    - `gain`: 增益（以 dB 为单位）。

#### 3. Change
- `public void Change(float frequency, float q = 1, float gain = 1.0f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化中心频率，范围 [0..0.5]。
    - `q`: Q 因子，默认为 1。
    - `gain`: 增益（以 dB 为单位），默认为 1.0f。

### 代码示例
以下是一个使用 PeakFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.BiQuad;

public class PeakFilterExample
{
    public static void Main()
    {
        // 定义中心频率、Q 因子和增益
        float frequency = 0.2f;
        float q = 1.0f;
        float gain = 3.0f;

        // 创建 PeakFilter 实例
        PeakFilter filter = new PeakFilter(frequency, q, gain);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的中心频率、Q 因子和增益
        filter.Change(0.3f, 0.8f, 6.0f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth 命名空间。

**频率与阶数。** 下面各参数表中凡对截止频率写作“范围 [0..0.5]”之处，实际范围都是开区间 (0, 0.5)：端点 0 和 0.5、NaN 以及无穷大会抛出 `ArgumentException`。`order` 必须至少为 1（`ArgumentOutOfRangeException`；过去 0 阶会得到退化的滤波器，负阶数会抛出无关的异常）。带通设计用两根之积计算每对极点的第二个根，因此 0.001..0.49 这样的宽频带在单精度下也不会损失精度。`Change(...)` 先做设计：设计被拒绝时，滤波器及其属性（`Frequency`、`Ripple` 等）保持原样。

## Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.BandPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.BandPassFilter 是一个用于实现带通巴特沃斯滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. BandPassFilter
- `public BandPassFilter(float frequencyLow, float frequencyHigh, int order)`
  - 构造 BandPassFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 BandPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth;

public class BandPassFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率和滤波器阶数
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;

        // 创建 BandPassFilter 实例
        BandPassFilter filter = new BandPassFilter(frequencyLow, frequencyHigh, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率和高截止频率
        filter.Change(0.2f, 0.4f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}

```
## Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.BandStopFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.BandStopFilter 是一个用于实现带阻巴特沃斯滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. BandStopFilter
- `public BandStopFilter(float frequencyLow, float frequencyHigh, int order)`
  - 构造 BandStopFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 BandStopFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth;
public class BandStopFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率和滤波器阶数
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;

        // 创建 BandStopFilter 实例
        BandStopFilter filter = new BandStopFilter(frequencyLow, frequencyHigh, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率和高截止频率
        filter.Change(0.2f, 0.4f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.HighPassFilter 是一个用于实现高通巴特沃斯滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. HighPassFilter
- `public HighPassFilter(float frequency, int order)`
  - 构造 HighPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 HighPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth;

public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率和滤波器阶数
        float frequency = 0.2f;
        int order = 4;

        // 创建 HighPassFilter 实例
        HighPassFilter filter = new HighPassFilter(frequency, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率
        filter.Change(0.3f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.LowPassFilter 是一个用于实现低通巴特沃斯滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. LowPassFilter
- `public LowPassFilter(float frequency, int order)`
  - 构造 LowPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。

### 代码示例
以下是一个使用 LowPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth;

public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率和滤波器阶数
        float frequency = 0.2f;
        int order = 4;

        // 创建 LowPassFilter 实例
        LowPassFilter filter = new LowPassFilter(frequency, order);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率
        filter.Change(0.3f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.PrototypeButterworth 类

Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth.PrototypeButterworth 是一个用于生成巴特沃斯滤波器原型的静态类。

### 方法

#### 1. Poles
- `public static ComplexFp32[] Poles(int order)`
  - 计算给定阶数的巴特沃斯滤波器的模拟极点。
  - 参数:
    - `order`: 滤波器阶数。
  - 返回值: 包含巴特沃斯滤波器极点的 ComplexFp32 数组。

### 代码示例
以下是一个使用 PrototypeButterworth 类中 Poles 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Butterworth;

public class PrototypeButterworthExample
{
    public static void Main()
    {
        // 定义滤波器阶数
        int order = 4;

        // 计算巴特沃斯滤波器的极点
        ComplexFp32[] poles = PrototypeButterworth.Poles(order);

        // 输出极点
        foreach (var pole in poles)
        {
            Console.WriteLine($"Pole: {pole.Real} + {pole.Imaginary}i");
        }
    }
}
```
---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI 命名空间。

**频率与阶数。** 下面各参数表中凡对截止频率写作“范围 [0..0.5]”之处，实际范围都是开区间 (0, 0.5)：端点 0 和 0.5、NaN 以及无穷大会抛出 `ArgumentException`。`order` 必须至少为 1（`ArgumentOutOfRangeException`；过去 0 阶会得到退化的滤波器，负阶数会抛出无关的异常）。带通设计用两根之积计算每对极点的第二个根，因此 0.001..0.49 这样的宽频带在单精度下也不会损失精度。`Change(...)` 先做设计：设计被拒绝时，滤波器及其属性（`Frequency`、`Ripple` 等）保持原样。

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.BandPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.BandPassFilter 是一个用于实现带通切比雪夫-I型滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. Ripple
- `public float Ripple { get; private set; }`
  - 获取纹波（以 dB 为单位）。

#### 4. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. BandPassFilter
- `public BandPassFilter(float frequencyLow, float frequencyHigh, int order, float ripple = 0.1f)`
  - 构造 BandPassFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order, float ripple = 0.1f)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh, float ripple = 0.1f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

### 代码示例
以下是一个使用 BandPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI;
public class BandPassFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率、滤波器阶数和纹波
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;
        float ripple = 0.1f;

        // 创建 BandPassFilter 实例
        BandPassFilter filter = new BandPassFilter(frequencyLow, frequencyHigh, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率、高截止频率和纹波
        filter.Change(0.2f, 0.4f, 0.2f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.BandStopFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.BandStopFilter 是一个用于实现带阻切比雪夫-I型滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. Ripple
- `public float Ripple { get; private set; }`
  - 获取纹波（以 dB 为单位）。

#### 4. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. BandStopFilter
- `public BandStopFilter(float frequencyLow, float frequencyHigh, int order, float ripple = 0.1f)`
  - 构造 BandStopFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order, float ripple = 0.1f)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh, float ripple = 0.1f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

### 代码示例
以下是一个使用 BandStopFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI;

public class BandStopFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率、滤波器阶数和纹波
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;
        float ripple = 0.1f;

        // 创建 BandStopFilter 实例
        BandStopFilter filter = new BandStopFilter(frequencyLow, frequencyHigh, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率、高截止频率和纹波
        filter.Change(0.2f, 0.4f, 0.2f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.HighPassFilter 是一个用于实现高通切比雪夫-I型滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. Ripple
- `public float Ripple { get; private set; }`
  - 获取纹波（以 dB 为单位）。

#### 3. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. HighPassFilter
- `public HighPassFilter(float frequency, int order, float ripple = 0.1f)`
  - 构造 HighPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order, float ripple = 0.1f)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency, float ripple = 0.1f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

### 代码示例
以下是一个使用 HighPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI;
public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率、滤波器阶数和纹波
        float frequency = 0.2f;
        int order = 4;
        float ripple = 0.1f;

        // 创建 HighPassFilter 实例
        HighPassFilter filter = new HighPassFilter(frequency, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率和纹波
        filter.Change(0.3f, 0.2f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.LowPassFilter 是一个用于实现低通切比雪夫-I型滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. Ripple
- `public float Ripple { get; private set; }`
  - 获取纹波（以 dB 为单位）。

#### 3. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. LowPassFilter
- `public LowPassFilter(float frequency, int order, float ripple = 0.1f)`
  - 构造 LowPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order, float ripple = 0.1f)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency, float ripple = 0.1f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。

### 代码示例
以下是一个使用 LowPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI;

public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率、滤波器阶数和纹波
        float frequency = 0.2f;
        int order = 4;
        float ripple = 0.1f;

        // 创建 LowPassFilter 实例
        LowPassFilter filter = new LowPassFilter(frequency, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率和纹波
        filter.Change(0.3f, 0.2f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.PrototypeChebyshevI 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI.PrototypeChebyshevI 是一个用于生成切比雪夫-I型滤波器原型的静态类。

### 方法

#### 1. Poles
- `public static ComplexFp32[] Poles(int order, float ripple = 0.1f)`
  - 计算给定阶数的切比雪夫-I型滤波器的模拟极点。
  - 参数:
    - `order`: 滤波器阶数。
    - `ripple`: 纹波（以 dB 为单位），默认为 0.1f。
  - 返回值: 包含切比雪夫-I型滤波器极点的 ComplexFp32 数组。

### 代码示例
以下是一个使用 PrototypeChebyshevI 类中 Poles 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevI;

public class PrototypeChebyshevIExample
{
    public static void Main()
    {
        // 定义滤波器阶数和纹波
        int order = 4;
        float ripple = 0.1f;

        // 计算切比雪夫-I型滤波器的极点
        ComplexFp32[] poles = PrototypeChebyshevI.Poles(order, ripple);

        // 输出极点
        foreach (var pole in poles)
        {
            Console.WriteLine($"Pole: {pole.Real} + {pole.Imaginary}i");
        }
    }
}
```

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII 命名空间。

**频率、阶数与单精度。**
- 频率参数是**阻带边缘**：增益在该处首次达到 `-ripple` dB（SciPy 和 MATLAB `cheby2` 的约定）；低通和高通有一个边缘，带通和带阻有两个。它们必须位于开区间 (0, 0.5) 内：端点和 NaN 会抛出 `ArgumentException`。`order` 必须至少为 1，`ripple` 必须是正的有限数（否则抛出 `ArgumentOutOfRangeException`）。`Change(...)` 先做设计：设计被拒绝时，滤波器及其属性（`Frequency`、`Ripple` 等）保持原样。
- 对于带通和带阻，`order` 是低通原型的阶数，因此传递函数的次数为 `2 * order`（与 SciPy 相同）。带通：阻带位于两个边缘之外。带阻：阻带位于两个边缘之间。
- 单精度类用 `float` 系数构造 `TransferFunction`，直接型在高阶、大衰减以及截止频率接近 0 或 0.5 时，会在系数的舍入中丢失响应。大致情况（判据：阻带边缘在 `-ripple` 的 0.1 dB 以内，且单位增益在 0.01 dB 以内；截止频率 0.05–0.45）：低通 / 高通在 20–40 dB 时可用到 5–6 阶，80 dB 时 3 阶；带通 / 带阻在 20–40 dB 时可用到 3 阶，60–80 dB 时为 1–3 阶；100 dB 时都不通过。要求较高的设计请使用 `*64` 类（`LowPassFilter64`、`HighPassFilter64`、`BandPassFilter64`、`BandStopFilter64`）或 `LowPassFilter<double>` 等：对于截止频率 0.05–0.45、阶数不超过 8 的设计，它们与 SciPy 的 `cheby2` 相差在 5e-7 以内；SciPy 自己的直接型（`ba`）系数在窄带高阶下也有同样的限制。

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.BandPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.BandPassFilter 是一个用于实现带通切比雪夫-II型滤波器的类。`ripple` 是**阻带衰减量（dB）**（对应 MATLAB `cheby2` 的 `Rs`；默认 20，必须为正）；`frequencyLow` / `frequencyHigh` 为阻带边缘。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低阻带边缘频率（归一化）：增益在该处首次达到 `-Ripple` dB。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高阻带边缘频率（归一化）：增益在该处首次达到 `-Ripple` dB。

#### 3. Ripple
- `public float Ripple { get; private set; }`
  - 获取阻带衰减量（以 dB 为单位）。

#### 4. Order
- `public int Order { get; }`
  - 获取滤波器阶数：即低通原型的阶数（传递函数的次数为 `2 * Order`）。

### 方法

#### 1. BandPassFilter
- `public BandPassFilter(float frequencyLow, float frequencyHigh, int order, float ripple = 20f)`
  - 构造 BandPassFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低阻带边缘频率，范围 (0..0.5)，不含端点。
    - `frequencyHigh`: 归一化高阻带边缘频率，范围 (0..0.5)，不含端点；必须大于 `frequencyLow`。
    - `order`: 低通原型的阶数，至少为 1（传递函数的次数为 `2 * order`）。
    - `ripple`: 阻带衰减量（以 dB 为单位，必须为正的有限数），默认为 20f。
  - 当某个频率不在 (0..0.5) 内或为 NaN、`frequencyLow` 不小于 `frequencyHigh`、`order` 小于 1、或 `ripple` 不是正的有限数时，抛出 `ArgumentException`。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order, float ripple = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低阻带边缘频率，范围 (0..0.5)，不含端点。
    - `frequencyHigh`: 归一化高阻带边缘频率，范围 (0..0.5)，不含端点。
    - `order`: 低通原型的阶数。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh, float ripple = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低阻带边缘频率，范围 (0..0.5)，不含端点。
    - `frequencyHigh`: 归一化高阻带边缘频率，范围 (0..0.5)，不含端点。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 BandPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII;

public class BandPassFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率、滤波器阶数和阻带衰减（dB）
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;
        float ripple = 40f;

        // 创建 BandPassFilter 实例
        BandPassFilter filter = new BandPassFilter(frequencyLow, frequencyHigh, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率、高截止频率和阻带衰减
        filter.Change(0.2f, 0.4f, 30f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.BandStopFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.BandStopFilter 是一个用于实现带阻切比雪夫-II型滤波器的类。`ripple` 是**阻带衰减量（dB）**（对应 MATLAB `cheby2` 的 `Rs`；默认 20，必须为正）；`frequencyLow` / `frequencyHigh` 为阻带边缘（阻带位于两者之间）。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低阻带边缘频率（归一化）：增益在该处首次达到 `-Ripple` dB。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高阻带边缘频率（归一化）：增益在该处首次达到 `-Ripple` dB。

#### 3. Ripple
- `public float Ripple { get; private set; }`
  - 获取阻带衰减量（以 dB 为单位）。

#### 4. Order
- `public int Order { get; }`
  - 获取滤波器阶数：即低通原型的阶数（传递函数的次数为 `2 * Order`）。

### 方法

#### 1. BandStopFilter
- `public BandStopFilter(float frequencyLow, float frequencyHigh, int order, float ripple = 20f)`
  - 构造 BandStopFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低阻带边缘频率，范围 (0..0.5)，不含端点。
    - `frequencyHigh`: 归一化高阻带边缘频率，范围 (0..0.5)，不含端点；必须大于 `frequencyLow`。
    - `order`: 低通原型的阶数，至少为 1（传递函数的次数为 `2 * order`）。
    - `ripple`: 阻带衰减量（以 dB 为单位，必须为正的有限数），默认为 20f。
  - 当某个频率不在 (0..0.5) 内或为 NaN、`frequencyLow` 不小于 `frequencyHigh`、`order` 小于 1、或 `ripple` 不是正的有限数时，抛出 `ArgumentException`。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order, float ripple = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低阻带边缘频率，范围 (0..0.5)，不含端点。
    - `frequencyHigh`: 归一化高阻带边缘频率，范围 (0..0.5)，不含端点。
    - `order`: 低通原型的阶数。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh, float ripple = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低阻带边缘频率，范围 (0..0.5)，不含端点。
    - `frequencyHigh`: 归一化高阻带边缘频率，范围 (0..0.5)，不含端点。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 BandStopFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII;

public class BandStopFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率、滤波器阶数和阻带衰减（dB）
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;
        float ripple = 40f;

        // 创建 BandStopFilter 实例
        BandStopFilter filter = new BandStopFilter(frequencyLow, frequencyHigh, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率、高截止频率和阻带衰减
        filter.Change(0.2f, 0.4f, 30f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.HighPassFilter 是一个用于实现高通切比雪夫-II型滤波器的类。`ripple` 是**阻带衰减量（dB）**（对应 MATLAB `cheby2` 的 `Rs`；默认 20，必须为正）；`frequency` 为阻带边缘。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取阻带边缘频率（归一化）：增益在该处首次达到 `-Ripple` dB。

#### 2. Ripple
- `public float Ripple { get; private set; }`
  - 获取阻带衰减量（以 dB 为单位）。

#### 3. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. HighPassFilter
- `public HighPassFilter(float frequency, int order, float ripple = 20f)`
  - 构造 HighPassFilter 实例。
  - 参数:
    - `frequency`: 归一化阻带边缘频率，范围 (0..0.5)，不含端点。
    - `order`: 滤波器阶数，至少为 1。
    - `ripple`: 阻带衰减量（以 dB 为单位，必须为正的有限数），默认为 20f。
  - 当 `frequency` 不在 (0..0.5) 内或为 NaN、`order` 小于 1、或 `ripple` 不是正的有限数时，抛出 `ArgumentException`。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order, float ripple = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化阻带边缘频率，范围 (0..0.5)，不含端点。
    - `order`: 滤波器阶数。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency, float ripple = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化阻带边缘频率，范围 (0..0.5)，不含端点。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 HighPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII;

public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率、滤波器阶数和阻带衰减（dB）
        float frequency = 0.2f;
        int order = 4;
        float ripple = 40f;

        // 创建 HighPassFilter 实例
        HighPassFilter filter = new HighPassFilter(frequency, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率和阻带衰减
        filter.Change(0.3f, 30f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.LowPassFilter 是一个用于实现低通切比雪夫-II型滤波器的类。`ripple` 是**阻带衰减量（dB）**（对应 MATLAB `cheby2` 的 `Rs`；默认 20，必须为正）；`frequency` 为阻带边缘，响应在该处恰为 `-ripple` dB（直流增益为 1）。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取阻带边缘频率（归一化）：增益在该处首次达到 `-Ripple` dB。

#### 2. Ripple
- `public float Ripple { get; private set; }`
  - 获取阻带衰减量（以 dB 为单位）。

#### 3. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. LowPassFilter
- `public LowPassFilter(float frequency, int order, float ripple = 20f)`
  - 构造 LowPassFilter 实例。
  - 参数:
    - `frequency`: 归一化阻带边缘频率，范围 (0..0.5)，不含端点。
    - `order`: 滤波器阶数，至少为 1。
    - `ripple`: 阻带衰减量（以 dB 为单位，必须为正的有限数），默认为 20f。
  - 当 `frequency` 不在 (0..0.5) 内或为 NaN、`order` 小于 1、或 `ripple` 不是正的有限数时，抛出 `ArgumentException`。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order, float ripple = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化阻带边缘频率，范围 (0..0.5)，不含端点。
    - `order`: 滤波器阶数。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency, float ripple = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化阻带边缘频率，范围 (0..0.5)，不含端点。
    - `ripple`: 阻带衰减量（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 LowPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII;

public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率、滤波器阶数和阻带衰减（dB）
        float frequency = 0.2f;
        int order = 4;
        float ripple = 40f;

        // 创建 LowPassFilter 实例
        LowPassFilter filter = new LowPassFilter(frequency, order, ripple);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率和阻带衰减
        filter.Change(0.3f, 30f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.PrototypeChebyshevII 类

Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII.PrototypeChebyshevII 是一个用于生成切比雪夫-II型滤波器原型的静态类（采用 MATLAB / SciPy `cheb2ap` 约定：阻带边缘位于 1 rad/s）。

### 方法

#### 1. Poles
- `public static ComplexFp32[] Poles(int order, float ripple = 20f)`
  - 计算给定阶数的切比雪夫-II型滤波器的模拟极点。
  - 参数:
    - `order`: 滤波器阶数，至少为 1（否则抛出 `ArgumentOutOfRangeException`）。
    - `ripple`: 阻带衰减量（以 dB 为单位，必须为正，否则抛出 `ArgumentOutOfRangeException`；无穷大或大到使 `10^(ripple/10)` 溢出时同样抛出），默认为 20f。
  - 返回值: 包含切比雪夫-II型滤波器极点的 ComplexFp32 数组。

#### 2. Zeros
- `public static ComplexFp32[] Zeros(int order)`
  - 计算给定阶数的切比雪夫-II型滤波器的模拟零点。奇数阶有一个位于无穷远的零点：它以虚轴上很远处的一个有限替身返回（单精度约 2.3e7，double 精度约 1.6e16），因此结果总是有 `order` 个零点（SciPy 的 `cheb2ap` 省略了这个零点）。
  - 参数:
    - `order`: 滤波器阶数，至少为 1（否则抛出 `ArgumentOutOfRangeException`）。
  - 返回值: 包含切比雪夫-II型滤波器零点的 ComplexFp32 数组。

### 代码示例
以下是一个使用 PrototypeChebyshevII 类中 Poles 和 Zeros 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.ChebyshevII;

public class PrototypeChebyshevIIExample
{
    public static void Main()
    {
        // 定义滤波器阶数和阻带衰减（dB）
        int order = 4;
        float ripple = 40f;

        // 计算切比雪夫-II型滤波器的极点
        ComplexFp32[] poles = PrototypeChebyshevII.Poles(order, ripple);

        // 输出极点
        foreach (var pole in poles)
        {
            Console.WriteLine($"Pole: {pole.Real} + {pole.Imaginary}i");
        }

        // 计算切比雪夫-II型滤波器的零点
        ComplexFp32[] zeros = PrototypeChebyshevII.Zeros(order);

        // 输出零点
        foreach (var zero in zeros)
        {
            Console.WriteLine($"Zero: {zero.Real} + {zero.Imaginary}i");
        }
    }
}

```

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic 命名空间。

**频率与阶数。** 下面各参数表中凡对截止频率写作“范围 [0..0.5]”之处，实际范围都是开区间 (0, 0.5)：端点 0 和 0.5、NaN 以及无穷大会抛出 `ArgumentException`。`order` 必须至少为 1（`ArgumentOutOfRangeException`；过去 0 阶会得到退化的滤波器，负阶数会抛出无关的异常）。带通设计用两根之积计算每对极点和零点的第二个根，因此 0.001..0.49 这样的宽频带在单精度下也不会损失精度。`Change(...)` 先做设计：设计被拒绝时，滤波器及其属性（`Frequency`、`Ripple` 等）保持原样。

## Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.BandPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.BandPassFilter 是一个用于实现带通椭圆滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. RipplePassband
- `public float RipplePassband { get; private set; }`
  - 获取通带纹波（以 dB 为单位）。

#### 4. RippleStopband
- `public float RippleStopband { get; private set; }`
  - 获取阻带纹波（以 dB 为单位）。

#### 5. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. BandPassFilter
- `public BandPassFilter(float frequencyLow, float frequencyHigh, int order, float ripplePass = 1f, float rippleStop = 20f)`
  - 构造 BandPassFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order, float ripplePass = 1, float rippleStop = 20)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh, float ripplePass = 1, float rippleStop = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 BandPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic;
public class BandPassFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率、滤波器阶数、通带纹波和阻带纹波
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;
        float ripplePass = 1f;
        float rippleStop = 20f;

        // 创建 BandPassFilter 实例
        BandPassFilter filter = new BandPassFilter(frequencyLow, frequencyHigh, order, ripplePass, rippleStop);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率、高截止频率、通带纹波和阻带纹波
        filter.Change(0.2f, 0.4f, 0.5f, 25f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.BandStopFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.BandStopFilter 是一个用于实现带阻椭圆滤波器的类。

### 属性

#### 1. FrequencyLow
- `public float FrequencyLow { get; private set; }`
  - 获取低截止频率。

#### 2. FrequencyHigh
- `public float FrequencyHigh { get; private set; }`
  - 获取高截止频率。

#### 3. RipplePassband
- `public float RipplePassband { get; private set; }`
  - 获取通带纹波（以 dB 为单位）。

#### 4. RippleStopband
- `public float RippleStopband { get; private set; }`
  - 获取阻带纹波（以 dB 为单位）。

#### 5. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. BandStopFilter
- `public BandStopFilter(float frequencyLow, float frequencyHigh, int order, float ripplePass = 1f, float rippleStop = 20f)`
  - 构造 BandStopFilter 实例。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequencyLow, float frequencyHigh, int order, float ripplePass = 1f, float rippleStop = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequencyLow, float frequencyHigh, float ripplePass = 1f, float rippleStop = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 BandStopFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic;

public class BandStopFilterExample
{
    public static void Main()
    {
        // 定义低截止频率、高截止频率、滤波器阶数、通带纹波和阻带纹波
        float frequencyLow = 0.1f;
        float frequencyHigh = 0.3f;
        int order = 4;
        float ripplePass = 1f;
        float rippleStop = 20f;

        // 创建 BandStopFilter 实例
        BandStopFilter filter = new BandStopFilter(frequencyLow, frequencyHigh, order, ripplePass, rippleStop);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的低截止频率、高截止频率、通带纹波和阻带纹波
        filter.Change(0.2f, 0.4f, 0.5f, 25f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}

```

## Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.HighPassFilter 是一个用于实现高通椭圆滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. RipplePassband
- `public float RipplePassband { get; private set; }`
  - 获取通带纹波（以 dB 为单位）。

#### 3. RippleStopband
- `public float RippleStopband { get; private set; }`
  - 获取阻带纹波（以 dB 为单位）。

#### 4. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. HighPassFilter
- `public HighPassFilter(float frequency, int order, float ripplePass = 1f, float rippleStop = 20f)`
  - 构造 HighPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order, float ripplePass = 1f, float rippleStop = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency, float ripplePass = 1f, float rippleStop = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 HighPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic;

public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率、滤波器阶数、通带纹波和阻带纹波
        float frequency = 0.2f;
        int order = 4;
        float ripplePass = 1f;
        float rippleStop = 20f;

        // 创建 HighPassFilter 实例
        HighPassFilter filter = new HighPassFilter(frequency, order, ripplePass, rippleStop);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率、通带纹波和阻带纹波
        filter.Change(0.3f, 0.5f, 25f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.LowPassFilter 是一个用于实现低通椭圆滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; private set; }`
  - 获取截止频率。

#### 2. RipplePassband
- `public float RipplePassband { get; private set; }`
  - 获取通带纹波（以 dB 为单位）。

#### 3. RippleStopband
- `public float RippleStopband { get; private set; }`
  - 获取阻带纹波（以 dB 为单位）。

#### 4. Order
- `public int Order { get; }`
  - 获取滤波器阶数。

### 方法

#### 1. LowPassFilter
- `public LowPassFilter(float frequency, int order, float ripplePass = 1, float rippleStop = 20f)`
  - 构造 LowPassFilter 实例。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

#### 2. MakeTf
- `private static TransferFunction MakeTf(float frequency, int order, float ripplePass = 1, float rippleStop = 20f)`
  - 生成传递函数。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。
  - 返回值: 传递函数。

#### 3. Change
- `public void Change(float frequency, float ripplePass = 1, float rippleStop = 20f)`
  - 在线更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。

### 代码示例
以下是一个使用 LowPassFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic;
public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率、滤波器阶数、通带纹波和阻带纹波
        float frequency = 0.2f;
        int order = 4;
        float ripplePass = 1f;
        float rippleStop = 20f;

        // 创建 LowPassFilter 实例
        LowPassFilter filter = new LowPassFilter(frequency, order, ripplePass, rippleStop);

        // 定义输入信号
        float[] inputSignal = { 1.0f, 2.0f, 3.0f, 4.0f, 5.0f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output: {output}");
        }

        // 更改滤波器的截止频率、通带纹波和阻带纹波
        filter.Change(0.3f, 0.5f, 25f);

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            float output = filter.Process(sample);
            Console.WriteLine($"Input: {sample}, Output after change: {output}");
        }
    }
}
```
## Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.PrototypeElliptic 类

Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic.PrototypeElliptic 是一个用于生成椭圆滤波器原型的静态类。

### 方法

#### 1. Poles
- `public static ComplexFp32[] Poles(int order, float ripplePass = 1f, float rippleStop = 20f)`
  - 计算给定阶数的椭圆滤波器的模拟极点。
  - 参数:
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。
  - 返回值: 包含椭圆滤波器极点的 ComplexFp32 数组。

#### 2. Zeros
- `public static ComplexFp32[] Zeros(int order, float ripplePass = 1, float rippleStop = 20)`
  - 计算给定阶数的椭圆滤波器的模拟零点。
  - 参数:
    - `order`: 滤波器阶数。
    - `ripplePass`: 通带纹波（以 dB 为单位），默认为 1f。
    - `rippleStop`: 阻带纹波（以 dB 为单位），默认为 20f。
  - 返回值: 包含椭圆滤波器零点的 ComplexFp32 数组。

#### 3. Landen
- `public static float[] Landen(float k, int iterCount = 12)`
  - 计算 Landen 序列。
  - 参数:
    - `k`: 参数 K。
    - `iterCount`: 迭代次数，默认为 12（改前为 5，在 Rs/Rp 比很大或阶数很高时会留下约 1e-6 的相对误差）。
  - 返回值: Landen 序列的浮点数组。

#### 4. Cde
- `public static ComplexFp32 Cde(ComplexFp32 x, float[] landen)`
  - 计算 Cde。
  - 参数:
    - `x`: 参数 X。
    - `landen`: Landen 序列。
  - 返回值: 计算结果的 ComplexFp32 值。

#### 5. Sne
- `public static ComplexFp32 Sne(ComplexFp32 x, float[] landen)`
  - 计算 Sne。
  - 参数:
    - `x`: 参数 X。
    - `landen`: Landen 序列。
  - 返回值: 计算结果的 ComplexFp32 值。

#### 6. Asne
- `public static ComplexFp32 Asne(ComplexFp32 x, float k, int iterCount = 12)`
  - 计算逆 Sne。
  - 参数:
    - `x`: 参数 X。
    - `k`: 参数 K。
    - `iterCount`: 迭代次数，默认为 12。
  - 返回值: 计算结果的 ComplexFp32 值。

### 代码示例
以下是一个使用 PrototypeElliptic 类中 Poles 和 Zeros 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Elliptic;

public class PrototypeEllipticExample
{
    public static void Main()
    {
        // 定义滤波器阶数、通带纹波和阻带纹波
        int order = 4;
        float ripplePass = 1f;
        float rippleStop = 20f;

        // 计算椭圆滤波器的极点
        ComplexFp32[] poles = PrototypeElliptic.Poles(order, ripplePass, rippleStop);

        // 输出极点
        foreach (var pole in poles)
        {
            Console.WriteLine($"Pole: {pole.Real} + {pole.Imaginary}i");
        }

        // 计算椭圆滤波器的零点
        ComplexFp32[] zeros = PrototypeElliptic.Zeros(order, ripplePass, rippleStop);

        // 输出零点
        foreach (var zero in zeros)
        {
            Console.WriteLine($"Zero: {zero.Real} + {zero.Imaginary}i");
        }
    }
}
```


---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Fda 命名空间。

## Vorcyc.Mathematics.SignalProcessing.Filters.Fda.DesignFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.Fda.DesignFilter 是一个提供滤波器设计和分析方法的静态类。

### 方法

#### 1. FirWinFdLp
- `public static float[] FirWinFdLp(int order, float frequency, float delay, WindowType window = WindowType.Blackman)`
  - 使用 sinc-window 方法设计理想的低通分数延迟 FIR 滤波器。
  - 参数:
    - `order`: 滤波器阶数。
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `delay`: 分数延迟。
    - `window`: 窗函数，默认为 `WindowType.Blackman`。
  - 返回值: 滤波器系数数组。

#### 2. FirWinFdHp
- `public static float[] FirWinFdHp(int order, float frequency, float delay, WindowType window = WindowType.Blackman)`
  - 使用 sinc-window 方法设计理想的高通分数延迟 FIR 滤波器。
  - 参数:
    - `order`: 滤波器阶数。
    - `frequency`: 归一化截止频率，范围 [0..0.5]。
    - `delay`: 分数延迟。
    - `window`: 窗函数，默认为 `WindowType.Blackman`。
  - 返回值: 滤波器系数数组。

#### 3. FirWinFdBp
- `public static float[] FirWinFdBp(int order, float frequencyLow, float frequencyHigh, float delay, WindowType window = WindowType.Blackman)`
  - 使用 sinc-window 方法设计理想的带通分数延迟 FIR 滤波器。
  - 参数:
    - `order`: 滤波器阶数。
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `delay`: 分数延迟。
    - `window`: 窗函数，默认为 `WindowType.Blackman`。
  - 返回值: 滤波器系数数组。

#### 4. FirWinFdBs
- `public static float[] FirWinFdBs(int order, float frequencyLow, float frequencyHigh, float delay, WindowType window = WindowType.Blackman)`
  - 使用 sinc-window 方法设计理想的带阻分数延迟 FIR 滤波器。
  - 参数:
    - `order`: 滤波器阶数。
    - `frequencyLow`: 归一化低截止频率，范围 [0..0.5]。
    - `frequencyHigh`: 归一化高截止频率，范围 [0..0.5]。
    - `delay`: 分数延迟。
    - `window`: 窗函数，默认为 `WindowType.Blackman`。
  - 返回值: 滤波器系数数组。

#### 5. FirWinFdAp
- `public static float[] FirWinFdAp(int order, float delay, WindowType window = WindowType.Blackman)`
  - 使用 sinc-window 方法设计理想的全通分数延迟 FIR 滤波器。
  - 参数:
    - `order`: 滤波器阶数。
    - `delay`: 分数延迟。
    - `window`: 窗函数，默认为 `WindowType.Blackman`。
  - 返回值: 滤波器系数数组。

#### 6. NormalizeKernel
- `public static void NormalizeKernel(float[] kernel, float frequency = 0)`
  - 在给定频率下归一化频率响应（将核系数归一化以将频率响应映射到 [0, 1]）。
  - 参数:
    - `kernel`: 核系数数组。
    - `frequency`: 频率，默认为 0。

### 代码示例
以下是一个使用 DesignFilter 类中 FirWinFdLp 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Fda;

public class DesignFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数、截止频率和分数延迟
        int order = 64;
        float frequency = 0.25f;
        float delay = 0.5f;

        // 设计低通分数延迟 FIR 滤波器
        float[] filterCoefficients = DesignFilter.FirWinFdLp(order, frequency, delay);

        // 输出滤波器系数
        foreach (var coeff in filterCoefficients)
        {
            Console.WriteLine($"Coefficient: {coeff}");
        }
    }
}

```
## Vorcyc.Mathematics.SignalProcessing.Filters.Fda.FilterBanks 类

Vorcyc.Mathematics.SignalProcessing.Filters.Fda.FilterBanks 是一个提供滤波器组设计方法的静态类。

### 方法

#### 1. Triangular
- `public static float[][] Triangular(int fftSize, int samplingRate, (float, float, float)[] frequencies, VtlnWarper? vtln = null, Func<float, float>? mapper = null)`
  - 基于给定的频率生成三角形滤波器组权重。
  - 参数:
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的信号采样率。
    - `frequencies`: 每个滤波器的频率元组数组（左、中、右）。
    - `vtln`: VTLN 频率扭曲器，默认为 null。
    - `mapper`: 频率尺度映射器（例如 herz-to-mel），仅用于适当加权，默认为 null。
  - 返回值: 滤波器组权重数组。

#### 2. Rectangular
- `public static float[][] Rectangular(int fftSize, int samplingRate, (float, float, float)[] frequencies, VtlnWarper? vtln = null, Func<float, float>? mapper = null)`
  - 基于给定的频率生成矩形滤波器组权重。
  - 参数:
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的信号采样率。
    - `frequencies`: 每个滤波器的频率元组数组（左、中、右）。
    - `vtln`: VTLN 频率扭曲器，默认为 null。
    - `mapper`: 频率尺度映射器（例如 herz-to-mel），默认为 null。
  - 返回值: 滤波器组权重数组。

#### 3. Trapezoidal
- `public static float[][] Trapezoidal(int fftSize, int samplingRate, (float, float, float)[] frequencies, VtlnWarper? vtln = null, Func<float, float>? mapper = null)`
  - 基于给定的频率生成 FIR 带通（接近梯形）滤波器组。
  - 参数:
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的信号采样率。
    - `frequencies`: 每个滤波器的频率元组数组（左、中、右）。
    - `vtln`: VTLN 频率扭曲器，默认为 null。
    - `mapper`: 频率尺度映射器（例如 herz-to-mel），默认为 null。
  - 返回值: 滤波器组权重数组。

#### 4. BiQuad
- `public static float[][] BiQuad(int fftSize, int samplingRate, (float, float, float)[] frequencies)`
  - 基于给定的频率生成 BiQuad 带通重叠滤波器。
  - 参数:
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的信号采样率。
    - `frequencies`: 每个滤波器的频率元组数组（左、中、右）。
  - 返回值: 滤波器组权重数组。

#### 5. HerzBands
- `public static (float, float, float)[] HerzBands(int combFilterCount, int samplingRate, float lowFreq = 0, float highFreq = 0f, bool overlap = false)`
  - 返回 Herz 频率尺度上均匀分布的频带的频率元组。
  - 参数:
    - `combFilterCount`: 滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `overlap`: 指示频带是否应重叠的标志，默认为 false。
  - 返回值: 频率元组数组。

#### 6. MelBands
- `public static (float, float, float)[] MelBands(int melFilterCount, int samplingRate, float lowFreq = 0f, float highFreq = 0f, bool overlap = true)`
  - 返回 Mel 频率尺度上均匀分布的频带的频率元组。
  - 参数:
    - `melFilterCount`: Mel 滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `overlap`: 指示频带是否应重叠的标志，默认为 true。
  - 返回值: 频率元组数组。

#### 7. MelBandsSlaney
- `public static (float, float, float)[] MelBandsSlaney(int melFilterCount, int samplingRate, float lowFreq = 0, float highFreq = 0, bool overlap = true)`
  - 返回 Mel 频率尺度上均匀分布的频带的频率元组（根据 M.Slaney 的公式）。
  - 参数:
    - `melFilterCount`: Mel 滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `overlap`: 指示频带是否应重叠的标志，默认为 true。
  - 返回值: 频率元组数组。

#### 8. BarkBands
- `public static (float, float, float)[] BarkBands(int barkFilterCount, int samplingRate, float lowFreq = 0f, float highFreq = 0f, bool overlap = true)`
  - 返回 Bark 频率尺度上均匀分布的频带的频率元组（Traunmueller, 1990）。
  - 参数:
    - `barkFilterCount`: Bark 滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `overlap`: 指示频带是否应重叠的标志，默认为 true。
  - 返回值: 频率元组数组。

#### 9. BarkBandsSlaney
- `public static (float, float, float)[] BarkBandsSlaney(int barkFilterCount, int samplingRate, float lowFreq = 0, float highFreq = 0f, bool overlap = true)`
  - 返回 Bark 频率尺度上均匀分布的频带的频率元组（Wang, 1992）。
  - 参数:
    - `barkFilterCount`: Bark 滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `overlap`: 指示频带是否应重叠的标志，默认为 true。
  - 返回值: 频率元组数组。

#### 10. CriticalBands
- `public static (float, float, float)[] CriticalBands(int filterCount, int samplingRate, float lowFreq = 0f, float highFreq = 0f)`
  - 返回临界频带的频率元组。
  - 参数:
    - `filterCount`: 滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
  - 返回值: 频率元组数组。

#### 11. OctaveBands
- `public static (float, float, float)[] OctaveBands(int octaveCount, int samplingRate, float lowFreq = 0f, float highFreq = 0f, bool overlap = false)`
  - 返回倍频程频带的频率元组。
  - 参数:
    - `octaveCount`: 倍频程滤波器数量。
    - `samplingRate`: 假定的信号采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `overlap`: 指示频带是否应重叠的标志，默认为 false。
  - 返回值: 频率元组数组。

#### 12. Chroma
- `public static float[][] Chroma(int fftSize, int samplingRate, int chromaCount = 12, float tuning = 0, float centerOctave = 5.0f, float octaveWidth = 2, int norm = 2, bool baseC = true)`
  - 生成色度特征滤波器组。
  - 参数:
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的采样率。
    - `chromaCount`: 色度特征数量，默认为 12。
    - `tuning`: 从 A440 偏离的调音，以色度 bin 的分数表示，默认为 0。
    - `centerOctave`: 如果 octaveWidth=0，则忽略 centerOctave。否则，它是高斯窗的中心，默认为 5.0f。
    - `octaveWidth`: 如果 octaveWidth=0，则形状为矩形。否则，它是高斯窗的宽度，默认为 2。
    - `norm`: 规范化：0 - 无规范化，1 - 应用 L1 规范化，2 - 应用 L2 规范化，默认为 2。
    - `baseC`: 如果 baseC=true，则滤波器组将从 'C' 开始。否则，滤波器组将从 'A' 开始，默认为 true。
  - 返回值: 滤波器组权重数组。

#### 13. MelBankSlaney
- `public static float[][] MelBankSlaney(int filterCount, int fftSize, int samplingRate, float lowFreq = 0f, float highFreq = 0f, bool normalizeGain = true, VtlnWarper? vtln = null)`
  - 创建重叠的三角形 Mel 滤波器（如 Malcolm Slaney 所建议）。
  - 参数:
    - `filterCount`: Mel 滤波器数量。
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `normalizeGain`: 如果应规范化增益，则为 true；如果所有滤波器应具有相同的高度 1.0，则为 false，默认为 true。
    - `vtln`: VTLN 频率扭曲器，默认为 null。
  - 返回值: 滤波器组权重数组。

#### 14. BarkBankSlaney
- `public static float[][] BarkBankSlaney(int filterCount, int fftSize, int samplingRate, float lowFreq = 0, float highFreq = 0, float width = 1)`
  - 创建重叠的梯形 Bark 滤波器（如 Malcolm Slaney 所建议）。
  - 参数:
    - `filterCount`: Bark 滤波器数量。
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `width`: 每个频带的恒定宽度，默认为 1。
  - 返回值: 滤波器组权重数组。

#### 15. Erb
- `public static float[][] Erb(int erbFilterCount, int fftSize, int samplingRate, float lowFreq = 0, float highFreq = 0, bool normalizeGain = true)`
  - 创建重叠的 ERB 滤波器。
  - 参数:
    - `erbFilterCount`: ERB 滤波器数量。
    - `fftSize`: 假定的 FFT 大小。
    - `samplingRate`: 假定的采样率。
    - `lowFreq`: 频率范围的下限，默认为 0。
    - `highFreq`: 频率范围的上限，默认为 0。
    - `normalizeGain`: 如果应规范化增益，则为 true；如果所有滤波器应具有相同的高度 1.0，则为 false，默认为 true。
  - 返回值: 滤波器组权重数组。

#### 16. Normalize
- `public static void Normalize(int filterCount, (float, float, float)[] frequencies, float[][] filterBank)`
  - 规范化权重（使每个频带中的能量大致相等）。
  - 参数:
    - `filterCount`: 滤波器数量。
    - `frequencies`: 每个滤波器的频率元组数组（左、中、右）。
    - `filterBank`: 滤波器组。

#### 17. Apply
- `public static void Apply(float[][] filterbank, float[] spectrum, float[] filtered)`
  - 将滤波器应用于频谱并填充结果滤波后的频谱。
  - 参数:
    - `filterbank`: 滤波器组。
    - `spectrum`: 频谱。
    - `filtered`: 滤波后的信号频谱。

#### 18. Apply
- `public static float[][] Apply(float[][] filterbank, IList<float[]> spectrogram)`
  - 将滤波器应用于给定序列中的所有频谱。
  - 参数:
    - `filterbank`: 滤波器组。
    - `spectrogram`: 滤波后信号的输出频谱。
  - 返回值: 滤波后的频谱数组。

#### 19. ApplyAndLog
- `public static void ApplyAndLog(float[][] filterbank, float[] spectrum, float[] filtered, float floor = float.Epsilon)`
  - 将滤波器应用于频谱，然后对结果频谱执行 Ln()。
  - 参数:
    - `filterbank`: 滤波器组。
    - `spectrum`: 频谱。
    - `filtered`: 滤波后的信号频谱。
    - `floor`: 对数操作的阈值，默认为 float.Epsilon。

#### 20. ApplyAndLog10
- `public static void ApplyAndLog10(float[][] filterbank, float[] spectrum, float[] filtered, float floor = float.Epsilon)`
  - 将滤波器应用于频谱，然后对结果频谱执行 Log10()。
  - 参数:
    - `filterbank`: 滤波器组。
    - `spectrum`: 频谱。
    - `filtered`: 滤波后的信号频谱。
    - `floor`: 对数操作的阈值，默认为 float.Epsilon。

#### 21. ApplyAndToDecibel
- `public static void ApplyAndToDecibel(float[][] filterbank, float[] spectrum, float[] filtered, float minLevel = 1e-10f)`
  - 将滤波器应用于频谱，然后对结果频谱执行 10*Log10()（添加以与 librosa 结果比较 MFCC 系数）。
  - 参数:
    - `filterbank`: 滤波器组。
    - `spectrum`: 频谱。
    - `filtered`: 滤波后的信号频谱。
    - `minLevel`: 对数操作的阈值，默认为 1e-10f。

#### 22. ApplyAndPow
- `public static void ApplyAndPow(float[][] filterbank, float[] spectrum, float[] filtered, float power = 1.0f / 3)`
  - 将滤波器应用于频谱，然后对结果频谱执行 Pow(x, power)。例如，在 PLP 中：power=1/3（立方根）。
  - 参数:
    - `filterbank`: 滤波器组。
    - `spectrum`: 频谱。
    - `filtered`: 滤波后的信号频谱。
    - `power`: 幂，默认为 1.0f / 3。

### 代码示例
以下是一个使用 FilterBanks 类中 Triangular 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Fda;

public class FilterBanksExample
{
    public static void Main()
    {
        // 定义 FFT 大小、采样率和频率元组
        int fftSize = 512;
        int samplingRate = 16000;
        (float, float, float)[] frequencies = { (100, 200, 300), (200, 300, 400), (300, 400, 500) };

        // 生成三角形滤波器组权重
        float[][] filterBank = FilterBanks.Triangular(fftSize, samplingRate, frequencies);

        // 输出滤波器组权重
        for (int i = 0; i < filterBank.Length; i++)
        {
            Console.WriteLine($"Filter {i + 1}:");
            foreach (var weight in filterBank[i])
            {
                Console.WriteLine(weight);
            }
        }
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Fda.Remez 类

Vorcyc.Mathematics.SignalProcessing.Filters.Fda.Remez 是一个基于 Remez (Parks-McClellan) 算法的最优等波纹滤波器设计器。

### 属性

#### 1. Order
- `public int Order { get; private set; }`
  - 获取滤波器阶数。

#### 2. Iterations
- `public int Iterations { get; private set; }`
  - 获取实际迭代次数。

#### 3. K
- `public int K { get; private set; }`
  - 获取极值频率的数量 (K = Order/2 + 2)。

#### 4. InterpolatedResponse
- `public float[] InterpolatedResponse { get; private set; }`
  - 获取插值频率响应。

#### 5. Error
- `public float[] Error { get; private set; }`
  - 获取误差数组。

#### 6. ExtremalFrequencies
- `public float[] ExtremalFrequencies`
  - 获取极值频率数组。

### 方法

#### 1. Remez
- `public Remez(int order, float[] frequencies, float[] desired, float[] weights, int gridDensity = 16)`
  - 构造 Remez 滤波器设计器。
  - 参数:
    - `order`: 滤波器阶数。
    - `frequencies`: 归一化频率数组。
    - `desired`: 给定频率下的期望响应值数组。
    - `weights`: 给定频率下的权重数组。
    - `gridDensity`: 网格密度，默认为 16。

#### 2. Design
- `public float[] Design(int maxIterations = 100)`
  - 设计最优等波纹滤波器并返回设计的滤波器的核。
  - 参数:
    - `maxIterations`: 最大迭代次数，默认为 100。
  - 返回值: 滤波器系数数组。

#### 3. DbToPassbandWeight
- `public static float DbToPassbandWeight(float ripple)`
  - 将波纹（以 dB 为单位）转换为通带权重。
  - 参数:
    - `ripple`: 波纹（以 dB 为单位）。
  - 返回值: 通带权重。

#### 4. DbToStopbandWeight
- `public static float DbToStopbandWeight(float ripple)`
  - 将波纹（以 dB 为单位）转换为阻带权重。
  - 参数:
    - `ripple`: 波纹（以 dB 为单位）。
  - 返回值: 阻带权重。

#### 5. EstimateOrder
- `public static int EstimateOrder(float fp, float fa, float dp, float da)`
  - 估计低通滤波器的阶数。
  - 参数:
    - `fp`: 通带边缘频率。
    - `fa`: 阻带边缘频率。
    - `dp`: 通带权重。
    - `da`: 阻带权重。
  - 返回值: 滤波器阶数。

#### 6. EstimateOrder
- `public static int EstimateOrder(float[] frequencies, float[] deltas)`
  - 估计具有自定义频带的滤波器的阶数。
  - 参数:
    - `frequencies`: 边缘频率数组。
    - `deltas`: 权重数组。
  - 返回值: 滤波器阶数。

### 代码示例
以下是一个使用 Remez 类中 Design 方法的示例，并在示例中加入了注释：

```csharp
using System;
using System.Text.RegularExpressions;
using Vorcyc.Mathematics.SignalProcessing.Filters.Fda;

public class RemezExample
{
    public static void Main()
    {
        // 定义滤波器阶数、频率、期望响应和权重
        int order = 57;
        float[] frequencies = { 0, 0.15f, 0.17f, 0.5f };
        float[] desired = { 1, 0 };
        float[] weights = { 0.01f, 0.1f };

        // 创建 Remez 实例
        var remez = new Remez(order, frequencies, desired, weights);

        // 设计滤波器并获取滤波器系数
        float[] kernel = remez.Design();

        // 输出滤波器系数
        foreach (var coeff in kernel)
        {
            Console.WriteLine($"Coefficient: {coeff}");
        }

        // 输出其他属性
        Console.WriteLine($"Iterations: {remez.Iterations}");
        Console.WriteLine($"Extremal Frequencies: {string.Join(", ", remez.ExtremalFrequencies)}");
        Console.WriteLine($"Interpolated Response: {string.Join(", ", remez.InterpolatedResponse)}");
        Console.WriteLine($"Error: {string.Join(", ", remez.Error)}");
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.Fda.VtlnWarper 类

Vorcyc.Mathematics.SignalProcessing.Filters.Fda.VtlnWarper 是一个用于实现类似于 Kaldi 实现的声道长度归一化 (VTLN) 的类。

### 属性

#### 1. _lowFreq
- `private readonly float _lowFreq`
  - 低频率。

#### 2. _highFreq
- `private readonly float _highFreq`
  - 高频率。

#### 3. _lowVtln
- `private readonly float _lowVtln`
  - VTLN 的低频率。

#### 4. _highVtln
- `private readonly float _highVtln`
  - VTLN 的高频率。

#### 5. _scale
- `private readonly float _scale`
  - 计算的中间参数。

#### 6. _scaleLeft
- `private readonly float _scaleLeft`
  - 计算的中间参数。

#### 7. _scaleRight
- `private readonly float _scaleRight`
  - 计算的中间参数。

### 方法

#### 1. VtlnWarper
- `public VtlnWarper(float alpha, float lowFrequency, float highFrequency, float lowVtln, float highVtln)`
  - 构造 VtlnWarper 实例。
  - 参数:
    - `alpha`: 扭曲因子。
    - `lowFrequency`: 低频率。
    - `highFrequency`: 高频率。
    - `lowVtln`: VTLN 的低频率。
    - `highVtln`: VTLN 的高频率。

#### 2. Warp
- `public float Warp(float frequency)`
  - 扭曲给定的频率。
  - 参数:
    - `frequency`: 要扭曲的频率。
  - 返回值: 扭曲后的频率。

### 代码示例
以下是一个使用 VtlnWarper 类中 Warp 方法的示例，并在示例中加入了注释：


```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Fda;

public class VtlnWarperExample
{
    public static void Main()
    {
        // 定义扭曲因子和频率范围
        float alpha = 1.2f;
        float lowFrequency = 100f;
        float highFrequency = 8000f;
        float lowVtln = 200f;
        float highVtln = 6000f;

        // 创建 VtlnWarper 实例
        var vtlnWarper = new VtlnWarper(alpha, lowFrequency, highFrequency, lowVtln, highVtln);

        // 扭曲频率并输出结果
        float[] frequencies = { 150f, 300f, 500f, 1000f, 4000f, 7000f };
        foreach (var freq in frequencies)
        {
            float warpedFreq = vtlnWarper.Warp(freq);
            Console.WriteLine($"Original Frequency: {freq}, Warped Frequency: {warpedFreq}");
        }
    }
}
```

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.OnePole 命名空间。


## Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.HighPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.HighPassFilter 是一个用于实现单极高通滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取截止频率。

### 方法

#### 1. HighPassFilter
- `public HighPassFilter(float frequency)`
  - 构造 HighPassFilter 实例。
  - 参数:
    - `frequency`: 截止频率。

#### 2. Change
- `public void Change(float frequency)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 截止频率。

### 私有方法

#### 1. SetCoefficients
- `private void SetCoefficients(float frequency)`
  - 根据给定的截止频率设置滤波器系数。
  - 参数:
    - `frequency`: 截止频率。

### 代码示例
以下是一个使用 HighPassFilter 类中 Change 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.OnePole;

public class HighPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率
        float frequency = 0.1f;

        // 创建 HighPassFilter 实例
        var highPassFilter = new HighPassFilter(frequency);

        // 更改截止频率
        highPassFilter.Change(0.2f);

        // 输出当前截止频率
        Console.WriteLine($"Current Cutoff Frequency: {highPassFilter.Frequency}");
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.LowPassFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.LowPassFilter 是一个用于实现单极低通滤波器的类。

### 属性

#### 1. Frequency
- `public float Frequency { get; protected set; }`
  - 获取截止频率。

### 方法

#### 1. LowPassFilter
- `public LowPassFilter(float frequency)`
  - 构造 LowPassFilter 实例。
  - 参数:
    - `frequency`: 截止频率。

#### 2. Change
- `public void Change(float frequency)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `frequency`: 截止频率。

### 私有方法

#### 1. SetCoefficients
- `private void SetCoefficients(float frequency)`
  - 根据给定的截止频率设置滤波器系数。
  - 参数:
    - `frequency`: 截止频率。

### 代码示例
以下是一个使用 LowPassFilter 类中 Change 方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.OnePole;

public class LowPassFilterExample
{
    public static void Main()
    {
        // 定义截止频率
        float frequency = 0.1f;

        // 创建 LowPassFilter 实例
        var lowPassFilter = new LowPassFilter(frequency);

        // 更改截止频率
        lowPassFilter.Change(0.2f);

        // 输出当前截止频率
        Console.WriteLine($"Current Cutoff Frequency: {lowPassFilter.Frequency}");
    }
}
```

## Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.OnePoleFilter 类

`Vorcyc.Mathematics.SignalProcessing.Filters.OnePole.OnePoleFilter` 是一个单极 IIR 滤波器类。

### 方法

#### 1. OnePoleFilter 构造函数
- `protected OnePoleFilter()`
  - 构造 `OnePoleFilter` 实例，使用默认的滤波器系数。

#### 2. OnePoleFilter 构造函数
- `public OnePoleFilter(float b, float a)`
  - 构造 `OnePoleFilter` 实例，使用指定的滤波器系数。
  - 参数:
    - `b`: 分子系数。
    - `a`: 极点。

#### 3. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. Reset
- `public override void Reset()`
  - 重置滤波器。

### 示例

以下是一个使用 OnePoleFilter 类构建和处理样本的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.OnePole;

public class OnePoleFilterExample
{
    public static void Main()
    {
        // 创建 OnePoleFilter 实例
        var filter = new OnePoleFilter(0.5f, 0.3f);

        // 定义输入信号
        float[] samples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理样本
        Console.WriteLine("Processed Samples:");
        foreach (var sample in samples)
        {
            var processedSample = filter.Process(sample);
            Console.WriteLine(processedSample);
        }

        // 重置滤波器
        filter.Reset();
    }
}

```

---

> 以下类型均位于 Vorcyc.Mathematics.SignalProcessing.Filters.Polyphase 命名空间。

## Vorcyc.Mathematics.SignalProcessing.Filters.Polyphase.PolyphaseSystem 类

Vorcyc.Mathematics.SignalProcessing.Filters.Polyphase.PolyphaseSystem 是一个多相滤波器系统类。

### 属性

#### 1. Filters
- `public FirFilter[] Filters { get; private set; }`
  - 获取传递函数为 E(z^k) 的多相滤波器。

#### 2. MultirateFilters
- `public FirFilter[] MultirateFilters { get; private set; }`
  - 获取用于多速率处理的传递函数为 E(z) 的多相滤波器。

### 方法

#### 1. PolyphaseSystem 构造函数
- `public PolyphaseSystem(float[] kernel, int n, int type = 1)`
  - 构造 PolyphaseSystem 实例，使用指定的滤波器核和滤波器数量。
  - 参数:
    - `kernel`: 滤波器核。
    - `n`: 多相滤波器的数量。
    - `type`: 多相系统类型（1 或 2）。

#### 2. Decimate
- `public DiscreteSignal Decimate(DiscreteSignal signal)`
  - 对输入信号进行多相抽取（适用于类型 I 系统）。
  - 参数:
    - `signal`: 输入信号。
  - 返回值: 抽取后的信号。

#### 3. Interpolate
- `public DiscreteSignal Interpolate(DiscreteSignal signal)`
  - 对输入信号进行多相插值（适用于类型 II 系统）。
  - 参数:
    - `signal`: 输入信号。
  - 返回值: 插值后的信号。

#### 4. Process
- `public float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 5. Reset
- `public void Reset()`
  - 重置多相滤波器。

#### 6. ApplyTo
- `public DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 处理整个信号并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

### 示例

以下是一个使用 PolyphaseSystem 类构建处理样本的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters.Polyphase;

public class PolyphaseSystemExample
{
    public static void Main()
    {
        // 定义滤波器核
        float[] kernel = { 1, 2, 3, 4, 3, 2, 1 };

        // 创建 PolyphaseSystem 实例
        var polyphaseSystem = new PolyphaseSystem(kernel, 3);

        // 定义输入信号
        float[] samples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        var signal = new DiscreteSignal(44100, samples);

        // 进行多相抽取
        var decimatedSignal = polyphaseSystem.Decimate(signal);

        // 输出抽取后的信号样本
        Console.WriteLine("Decimated Signal:");
        foreach (var sample in decimatedSignal.Samples)
        {
            Console.WriteLine(sample);
        }

        // 进行多相插值
        var interpolatedSignal = polyphaseSystem.Interpolate(signal);

        // 输出插值后的信号样本
        Console.WriteLine("Interpolated Signal:");
        foreach (var sample in interpolatedSignal.Samples)
        {
            Console.WriteLine(sample);
        }

        // 重置多相滤波器
        polyphaseSystem.Reset();
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.CombFeedbackFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.CombFeedbackFilter 是一个用于实现反馈梳状滤波器的类。

### 属性

无公开属性。

### 方法

#### 1. CombFeedbackFilter 构造函数
- `public CombFeedbackFilter(int m, float b0 = 1.0f, float am = 0.6f)`
  - 构造 CombFeedbackFilter 实例。
  - 参数:
    - `m`: 延迟。
    - `b0`: 系数 b0，默认为 1.0f。
    - `am`: 系数 am，默认为 0.6f。

#### 2. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 3. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 4. Change
- `public void Change(float b0, float am)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `b0`: 系数 b0。
    - `am`: 系数 am。

### 代码示例
以下是一个使用 CombFeedbackFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class CombFeedbackFilterExample
{
    public static void Main()
    {
        // 创建 CombFeedbackFilter 实例
        var combFilter = new CombFeedbackFilter(4, 1.0f, 0.6f);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        var signal = new DiscreteSignal(44100, inputSignal);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = combFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 更改滤波器系数
        combFilter.Change(0.8f, 0.4f);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = combFilter.Process(sample);
            Console.WriteLine($"Processed Sample after change: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.CombFeedforwardFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.CombFeedforwardFilter 是一个用于实现前馈梳状滤波器的类。

### 属性

无公开属性。

### 方法

#### 1. CombFeedforwardFilter 构造函数
- `public CombFeedforwardFilter(int m, float b0 = 1f, float bm = 0.5f, bool normalize = true)`
  - 构造 CombFeedforwardFilter 实例。
  - 参数:
    - `m`: 延迟。
    - `b0`: 系数 b0，默认为 1f。
    - `bm`: 系数 bm，默认为 0.5f。
    - `normalize`: 是否归一化频率响应，默认为 true。

#### 2. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 3. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 4. Change
- `public void Change(float b0, float bm)`
  - 更改滤波器系数（保持滤波器状态）。
  - 参数:
    - `b0`: 系数 b0。
    - `bm`: 系数 bm。

### 代码示例
以下是一个使用 CombFeedforwardFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class CombFeedforwardFilterExample
{
    public static void Main()
    {
        // 创建 CombFeedforwardFilter 实例
        var combFilter = new CombFeedforwardFilter(4, 1f, 0.5f);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        var signal = new DiscreteSignal(44100, inputSignal);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = combFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 更改滤波器系数
        combFilter.Change(0.8f, 0.4f);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = combFilter.Process(sample);
            Console.WriteLine($"Processed Sample after change: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.DcRemovalFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.DcRemovalFilter 是一个用于实现直流偏移去除的 IIR 滤波器类。

### 属性

无公开属性。

### 方法

#### 1. DcRemovalFilter 构造函数
- `public DcRemovalFilter(float r = 0.995f)`
  - 构造 DcRemovalFilter 实例。
  - 参数:
    - `r`: R 系数，通常在 [0.9, 1] 范围内，默认为 0.995f。

#### 2. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 3. Reset
- `public override void Reset()`
  - 重置滤波器。

### 代码示例
以下是一个使用 DcRemovalFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class DcRemovalFilterExample
{
    public static void Main()
    {
        // 创建 DcRemovalFilter 实例
        var dcRemovalFilter = new DcRemovalFilter(0.995f);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = dcRemovalFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        dcRemovalFilter.Reset();
    }
}
```



## Vorcyc.Mathematics.SignalProcessing.Filters.DeEmphasisFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.DeEmphasisFilter 是一个用于实现去加重的 IIR 滤波器类。

### 属性

无公开属性。

### 方法

#### 1. DeEmphasisFilter 构造函数
- `public DeEmphasisFilter(float a = 0.97f, bool normalize = false)`
  - 构造 DeEmphasisFilter 实例。
  - 参数:
    - `a`: 去加重系数，默认为 0.97f。
    - `normalize`: 是否归一化频率响应，默认为 false。

### 代码示例
以下是一个使用 DeEmphasisFilter 类中构造函数的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class DeEmphasisFilterExample
{
    public static void Main()
    { 
        // 创建 DeEmphasisFilter 实例
        var deEmphasisFilter = new DeEmphasisFilter(0.97f, true);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = deEmphasisFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        deEmphasisFilter.Reset();
    }
}
```



## Vorcyc.Mathematics.SignalProcessing.Filters.HilbertFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.HilbertFilter 是一个用于实现 Hilbert 滤波器的类。

### 属性

#### 1. Size
- `public int Size { get; }`
  - 获取滤波器的大小。

### 方法

#### 1. HilbertFilter 构造函数
- `public HilbertFilter(int size = 128)`
  - 构造 HilbertFilter 实例。
  - 参数:
    - `size`: 滤波器的大小，默认为 128。

#### 2. MakeKernel
- `private static IEnumerable<float> MakeKernel(int size)`
  - 生成给定大小的滤波器核。
  - 参数:
    - `size`: 核的大小。
  - 返回值: 滤波器核的浮点数数组。

### 代码示例
以下是一个使用 HilbertFilter 类中构造函数的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class HilbertFilterExample
{
    public static void Main()
    {
        // 创建 HilbertFilter 实例
        var hilbertFilter = new HilbertFilter(128);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = hilbertFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.MedianFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.MedianFilter 是一个用于实现中值滤波器的类。

### 属性

#### 1. Size
- `public int Size { get; }`
  - 获取中值滤波器的大小。

### 方法

#### 1. MedianFilter 构造函数
- `public MedianFilter(int size = 9)`
  - 构造 MedianFilter 实例。
  - 参数:
    - `size`: 滤波器的大小，默认为 9。

#### 2. ApplyTo
- `public DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 3. Process
- `public float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. Reset
- `public void Reset()`
  - 重置滤波器。

### 代码示例
以下是一个使用 MedianFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class MedianFilterExample
{
    public static void Main()
    {
        // 创建 MedianFilter 实例
        var medianFilter = new MedianFilter(9);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = medianFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        medianFilter.Reset();
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.MedianFilter2 类

Vorcyc.Mathematics.SignalProcessing.Filters.MedianFilter2 是一个用于实现中值滤波器的类。它的实现比 `MedianFilter` 类稍快，但仅适用于较小的滤波器尺寸（不超过 5 左右）。

### 属性

#### 1. Size
- `public int Size { get; }`
  - 获取中值滤波器的大小。

### 方法

#### 1. MedianFilter2 构造函数
- `public MedianFilter2(int size = 9)`
  - 构造 MedianFilter2 实例。
  - 参数:
    - `size`: 滤波器的大小，默认为 9。

#### 2. ApplyTo
- `public DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 3. Process
- `public float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. Reset
- `public void Reset()`
  - 重置滤波器。

### 代码示例
以下是一个使用 MedianFilter2 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class MedianFilter2Example
{
    public static void Main()
    {
        // 创建 MedianFilter2 实例
        var medianFilter2 = new MedianFilter2(9);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = medianFilter2.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        medianFilter2.Reset();
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.MovingAverageFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.MovingAverageFilter 是一个用于实现非递归移动平均滤波器的类。

### 属性

#### 1. Size
- `public int Size { get; }`
  - 获取滤波器的大小。

### 方法

#### 1. MovingAverageFilter 构造函数
- `public MovingAverageFilter(int size = 9)`
  - 构造 MovingAverageFilter 实例。
  - 参数:
    - `size`: 滤波器的大小，默认为 9。

#### 2. MakeKernel
- `private static IEnumerable<float> MakeKernel(int size)`
  - 生成给定大小的滤波器核。
  - 参数:
    - `size`: 核的大小。
  - 返回值: 滤波器核的浮点数数组。

### 代码示例
以下是一个使用 MovingAverageFilter 类中构造函数的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class MovingAverageFilterExample
{
    public static void Main()
    {
        // 创建 MovingAverageFilter 实例
        var movingAverageFilter = new MovingAverageFilter(9);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = movingAverageFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.MovingAverageRecursiveFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.MovingAverageRecursiveFilter 是一个用于实现快速递归移动平均滤波器的类。

### 属性

#### 1. Size
- `public int Size { get; }`
  - 获取滤波器的大小。

### 方法

#### 1. MovingAverageRecursiveFilter 构造函数
- `public MovingAverageRecursiveFilter(int size = 9)`
  - 构造 MovingAverageRecursiveFilter 实例。
  - 参数:
    - `size`: 滤波器的大小，默认为 9。

#### 2. MakeNumerator
- `private static float[] MakeNumerator(int size)`
  - 生成给定大小的滤波器分子。
  - 参数:
    - `size`: 分子的大小。
  - 返回值: 滤波器分子的浮点数数组。

#### 3. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 4. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 5. Reset
- `public override void Reset()`
  - 重置滤波器。

### 代码示例
以下是一个使用 MovingAverageRecursiveFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class MovingAverageRecursiveFilterExample
{
    public static void Main()
    {
        // 创建 MovingAverageRecursiveFilter 实例
        var movingAverageRecursiveFilter = new MovingAverageRecursiveFilter(9);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        var signal = new DiscreteSignal(44100, inputSignal);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = movingAverageRecursiveFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        movingAverageRecursiveFilter.Reset();
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.PreEmphasisFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.PreEmphasisFilter 是一个用于实现预加重 FIR 滤波器的类。

### 属性

无公开属性。

### 方法

#### 1. PreEmphasisFilter 构造函数
- `public PreEmphasisFilter(float a = 0.97f, bool normalize = false)`
  - 构造 PreEmphasisFilter 实例。
  - 参数:
    - `a`: 预加重系数，默认为 0.97f。
    - `normalize`: 是否归一化频率响应，默认为 false。

#### 2. Process
- `public override float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 3. ApplyTo
- `public override DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 4. Reset
- `public override void Reset()`
  - 重置滤波器。

### 代码示例
以下是一个使用 PreEmphasisFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class PreEmphasisFilterExample
{
    public static void Main()
    {
        // 创建 PreEmphasisFilter 实例
        var preEmphasisFilter = new PreEmphasisFilter(0.97f, true);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        var signal = new DiscreteSignal(44100, inputSignal);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = preEmphasisFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        preEmphasisFilter.Reset();
    }
}
```



## Vorcyc.Mathematics.SignalProcessing.Filters.RastaFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.RastaFilter 是一个用于实现 RASTA 滤波器（用于鲁棒语音处理）的 IIR 滤波器类。

### 属性

无公开属性。

### 方法

#### 1. RastaFilter 构造函数
- `public RastaFilter(float pole = 0.98f)`
  - 构造 RastaFilter 实例。
  - 参数:
    - `pole`: 极点，默认为 0.98f。

### 代码示例
以下是一个使用 RastaFilter 类中构造函数的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class RastaFilterExample
{
    public static void Main()
    {
        // 创建 RastaFilter 实例
        var rastaFilter = new RastaFilter(0.98f);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = rastaFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.SavitzkyGolayFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.SavitzkyGolayFilter 是一个用于实现 Savitzky-Golay 滤波器的 FIR 滤波器类。

### 属性

#### 1. Size
- `public int Size { get; }`
  - 获取滤波器的大小。

### 方法

#### 1. SavitzkyGolayFilter 构造函数
- `public SavitzkyGolayFilter(int size, int deriv = 0)`
  - 构造 SavitzkyGolayFilter 实例。
  - 参数:
    - `size`: 滤波器的大小（必须是范围 [5..31] 内的奇数）。
    - `deriv`: 导数（必须是 0、1 或 2），默认为 0。

### 代码示例
以下是一个使用 SavitzkyGolayFilter 类中构造函数的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class SavitzkyGolayFilterExample
{
    public static void Main()
    {
        // 创建 SavitzkyGolayFilter 实例
        var sgFilter = new SavitzkyGolayFilter(11, 0);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = sgFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.ThiranFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.ThiranFilter 是一个用于实现 N 阶 Thiran 全通插值滤波器的 IIR 滤波器类。

### 属性

无公开属性。

### 方法

#### 1. ThiranFilter 构造函数
- `public ThiranFilter(int order, float delta)`
  - 构造 ThiranFilter 实例。
  - 参数:
    - `order`: 滤波器阶数。
    - `delta`: 分数延迟。

#### 2. MakeTf
- `private static TransferFunction MakeTf(int order, float delta)`
  - 生成传递函数。
  - 参数:
    - `order`: 滤波器阶数。
    - `delta`: 分数延迟。
  - 返回值: 生成的 `TransferFunction` 对象。

#### 3. ThiranCoefficient
- `private static float ThiranCoefficient(int k, int n, float delta)`
  - 计算传递函数分母的第 k 个系数。
  - 参数:
    - `k`: 系数索引。
    - `n`: 滤波器阶数。
    - `delta`: 分数延迟。
  - 返回值: 计算的系数。

### 代码示例
以下是一个使用 ThiranFilter 类中构造函数的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class ThiranFilterExample
{
    public static void Main()
    {
        // 定义滤波器阶数和分数延迟
        int order = 13; float delta = 13.4f;

        // 创建 ThiranFilter 实例
        var thiranFilter = new ThiranFilter(order, delta);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // 处理信号并输出结果
        foreach (var sample in inputSignal)
        {
            var processedSample = thiranFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }
    }
}
```


## Vorcyc.Mathematics.SignalProcessing.Filters.WienerFilter 类

Vorcyc.Mathematics.SignalProcessing.Filters.WienerFilter 是一个用于实现维纳滤波器的类。其实现与 `scipy.signal.wiener()` 相同。

### 属性

无公开属性。

### 方法

#### 1. WienerFilter 构造函数
- `public WienerFilter(int size = 3, float noise = 0.0f)`
  - 构造 WienerFilter 实例。
  - 参数:
    - `size`: 维纳滤波器的大小，默认为 3。
    - `noise`: 估计的噪声功率，默认为 0.0f。

#### 2. ApplyTo
- `public DiscreteSignal ApplyTo(DiscreteSignal signal, FilteringMethod method = FilteringMethod.Auto)`
  - 将滤波器应用于整个信号，并返回新的滤波信号。
  - 参数:
    - `signal`: 输入信号。
    - `method`: 过滤方法，默认为 `FilteringMethod.Auto`。
  - 返回值: 处理后的 `DiscreteSignal` 对象。

#### 3. Process
- `public float Process(float sample)`
  - 处理一个样本。
  - 参数:
    - `sample`: 输入样本。
  - 返回值: 处理后的样本。

#### 4. Reset
- `public void Reset()`
  - 重置滤波器。

### 代码示例
以下是一个使用 WienerFilter 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Filters;

public class WienerFilterExample
{
    public static void Main()
    {
        // 创建 WienerFilter 实例
        var wienerFilter = new WienerFilter(3, 0.0f);

        // 定义输入信号
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        var signal = new DiscreteSignal(44100, inputSignal);

        // 处理信号并输出结果
        foreach (var sample in signal.Samples)
        {
            var processedSample = wienerFilter.Process(sample);
            Console.WriteLine($"Processed Sample: {processedSample}");
        }

        // 重置滤波器
        wienerFilter.Reset();
    }
}
```

---

## 卡尔曼滤波器

`Vorcyc.Mathematics.SignalProcessing.Filters.Kalman` 命名空间提供状态估计滤波器。表中的类型均为泛型（`T` 为浮点类型）；现成的趋势滤波与平滑（`float`，0.11.2）见表后。

| 类型 | 说明 |
|------|------|
| `StandardKalmanFilter1D<T>` | 一维标准卡尔曼滤波器；结合线性模型与测量值递归估计状态（预测 + 更新）。 |
| `StandardKalmanFilter2D<T>` | 二维（矩阵）标准卡尔曼滤波器，用于两状态线性系统。 |
| `ExtendedKalmanFilter1D<T>` | 一维扩展卡尔曼滤波器；通过用户提供的函数对非线性模型/观测进行线性化。 |
| `ExtendedKalmanFilter2D<T>` | 二维（矩阵）扩展卡尔曼滤波器，用于非线性系统。 |
| `UnscentedKalmanFilter1D<T>` | 一维无迹卡尔曼滤波器；通过无迹变换处理非线性（无需显式线性化）。 |
| `SquareRootKalmanFilter1D<T>` | 一维平方根卡尔曼滤波器；传递协方差的平方根以提升数值稳定性。 |
| `InformationFilter1D<T>` | 一维信息滤波器；以信息矩阵（协方差矩阵的逆）表示不确定性。 |
| `ParticleFilter1D<T>` | 一维粒子滤波器；以加权粒子云表示后验分布并进行重要性重采样（非线性/非高斯）。 |

### Kalman 趋势滤波与平滑（0.11.2）

`KalmanTrend`（整段信号）与 `KalmanTrendFilter`（逐样本）是现成的卡尔曼估计器，针对最常见的任务：被白色测量噪声污染的缓变信号 `z[t] = x[t] + v[t]`。与滑动平均或 Savitzky–Golay 滤波器不同，它们能跨越缺失样本并给出把握程度，能剔除离群点，并返回估计的不确定度。它们处理 `float` 样本；需要自定义模型时请使用上表中的泛型滤波器。模型是固定的，噪声统计量由调用者给出（或估计一次），所以它不属于 `Adaptive` 命名空间意义上的自适应滤波器。

| `KalmanTrendModel` | 状态 | 其平滑器是 | 典型用途 |
|---|---|---|---|
| `LocalLevel` | 水平（随机游走） | 一阶差分惩罚（Whittaker）平滑器 | 立即跟随阶跃与拐点；在平台之间跳变的读数 |
| `LocalTrend` | 水平与斜率（斜率为随机游走） | 离散三次平滑样条（二阶差分惩罚） | 弯曲的趋势，偏差小得多，并可得到斜率（导数） |

估计只取决于**一个数**：过程噪声方差（`LocalLevel` 为水平的，`LocalTrend` 为斜率的）与测量噪声方差之比 `processToMeasurementRatio`。比值越小，平滑越强。`KalmanTrend.EquivalentWindow(model, ratio)` 给出平滑器平均的样本数（对白噪声降低同样方差的滑动平均长度：`LocalLevel` 约 `4 / sqrt(ratio)`，`LocalTrend` 约 `3.77 / ratio^(1/4)`；因果滤波器约为其一半），`KalmanTrend.RatioForWindow(model, window)` 是其逆运算。测量方差只缩放不确定度与门限；传入 `double.NaN`（或 0）则用 `KalmanTrend.EstimateMeasurementVariance` 从信号估计（一阶差分的稳健离散度；对相对噪声并不平滑的信号，例如单频音，结果会偏大）。

```csharp
// 因果；平滑器（Rauch–Tung–Striebel，零相位）参数相同
public static KalmanTrendResult Filter(ReadOnlySpan<float> samples, KalmanTrendModel model, double processToMeasurementRatio,
    double measurementVariance = double.NaN, double gateSigma = 0, KalmanTrendOutputs outputs = KalmanTrendOutputs.None)
public static KalmanTrendResult Smooth(ReadOnlySpan<float> samples, KalmanTrendModel model, double processToMeasurementRatio,
    double measurementVariance = double.NaN, double gateSigma = 0, KalmanTrendOutputs outputs = KalmanTrendOutputs.None)
public static double EstimateMeasurementVariance(ReadOnlySpan<float> samples)
public static double EquivalentWindow(KalmanTrendModel model, double processToMeasurementRatio)
public static double RatioForWindow(KalmanTrendModel model, double window)
```

- **缺失样本。** NaN 或无穷大的样本视为缺失：滤波器沿模型滑行（`LocalLevel` 保持不动，`LocalTrend` 沿斜率继续），平滑器像惩罚最小二乘那样跨过空缺，`StdDev` 在空缺处增大。第一个有限样本之前滤波后的水平为 NaN；没有任何有限样本的信号处处为 NaN。
- **离群门限。** `gateSigma` ≥ 1（常用 3 … 5；0 表示关闭门限）时，新息超过该倍数标准差的样本被拒绝，按缺失处理。连续拒绝 3 次之后，估计器认为信号确实发生了移动（*断点*）：放大不确定度并接受下一个样本。因此阶跃在 3 个样本之后被跟上，而单个尖峰不会进入估计。
- **输出。** `KalmanTrendOutputs` 的标志：`Slope`（每样本的单位数，仅 `LocalTrend`；对平滑器为 `level[t + 1] - level[t]`）、`StdDev`（水平估计的标准差）、`StandardizedInnovation`（前向传递的一步预测误差除以其标准差：模型正确时为单位方差白噪声，超过 3 则是离群点或变化）和 `All`。每个输出占用一个数组。
- **结果。** `KalmanTrendResult`：`Level`、`Slope`、`StdDev`、`StandardizedInnovation`（未请求时为 null）、`MeasurementVariance` 与 `ProcessVariance`（实际使用的值）、`MissingCount`、`RejectedCount`、`BreakCount`、`IsSmoothed`。
- **开销。** `Smooth` 每 4096 个样本保存一个状态检查点，再逐块向后重算滤波器：三遍扫描，除输出外内存与 `n / 4096` 成正比。两百万个样本约需 0.1 秒。
- **流式。** `KalmanTrendFilter(model, processToMeasurementRatio, measurementVariance, gateSigma)` 实现 `IOnlineFilter`：`Process(sample)` 返回水平，并更新 `Level`、`Slope`、`LevelStdDev`、`StandardizedInnovation` 与 `LastSampleRejected`；`Reset()` 让它从下一个有限样本重新开始。数据流没有可供估计测量方差的整段信号，因此需要自行给出（正数）。

```csharp
using Vorcyc.Mathematics.SignalProcessing.Filters.Kalman;

// 约 100 个样本的平滑，离群点按 4 sigma 门限，95 % 区间；NaN 表示缺失样本
var ratio = KalmanTrend.RatioForWindow(KalmanTrendModel.LocalTrend, 100);
var r = KalmanTrend.Smooth(signal, KalmanTrendModel.LocalTrend, ratio, gateSigma: 4,
    outputs: KalmanTrendOutputs.Slope | KalmanTrendOutputs.StdDev);
for (int t = 0; t < signal.Length; t++)
{
    float lower = r.Level[t] - 1.96f * r.StdDev![t];
    float upper = r.Level[t] + 1.96f * r.StdDev![t];
}
Console.WriteLine($"R = {r.MeasurementVariance:G3}, missing {r.MissingCount}, rejected {r.RejectedCount}, breaks {r.BreakCount}");

// 逐样本
var kf = new KalmanTrendFilter(KalmanTrendModel.LocalLevel, processToMeasurementRatio: 1e-3, measurementVariance: 0.04, gateSigma: 4);
foreach (var sample in stream)
    Console.WriteLine($"{kf.Process(sample)} ± {kf.LevelStdDev}");
```