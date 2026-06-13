当前位置 : [首页](HOME_zh.md)/[计算上下文模块](Module_ComputingContext_zh.md)

# 计算上下文模块 - ComputingContext

轻量级 **CPU 执行策略**，用于在单次调用或代码块级别选择标量、SIMD 或并行实现，而无需全局可变状态。已覆盖 FFT、统计、线性代数、批深度学习、MFCC/音频前端与训练入口（见下文「已接入 API」）。

> **不含 GPU**：`ComputingContext` 仅调度 CPU（标量 / SIMD / 多线程）。主包已放弃内置 CUDA/ILGPU，详见 [GPU 策略说明](Module_GPU_Policy_zh.md)。

命名空间：`Vorcyc.Mathematics`

---

## 核心类型

| 类型 | 说明 |
|------|------|
| `ComputingContext` | 不可变执行策略（`Normal` / `Simd` / `Parallel` / `Auto`） |
| `ComputingScope` | `AsyncLocal` 作用域；`using (ComputingScope.Enter(ctx)) { ... }` |
| `CpuExecutionMode` | CPU 模式枚举 |
| `ComputingContextExecution` | 并行阈值与 worker 数辅助 |

### 解析顺序

```
显式 context 参数  >  ComputingContext.Current（作用域）  >  Default
```

`context: null` 表示「不指定」，走上述解析链，**不是**强制标量。

### 预设

```csharp
ComputingContext.Normal    // 标量
ComputingContext.Simd      // SIMD
ComputingContext.Parallel  // 并行（大数据）
ComputingContext.Auto      // 按 problemSize 启发式
ComputingContext.Default   // 进程级默认（初始为 Auto）
```

`Auto` 阈值（元素/flop 数）：≥1024 → SIMD，≥16384 → Parallel（见 `ResolveCpuMode`）。

---

## 使用方式

### 1. 默认（不传参）

```csharp
signal.TransformToFrequencyDomain();
values.Sum();
var c = a * b;
```

### 2. 单次显式指定

```csharp
signal.TransformToFrequencyDomain(ComputingContext.Parallel, WindowType.Hamming);
FastFourierTransform.Forward(input, output, ComputingContext.Simd);
var sum = span.Sum(ComputingContext.Parallel);
var product = Matrix.Multiply(a, b, ComputingContext.Parallel);
```

### 3. 作用域（管道内多次调用）

```csharp
using (ComputingScope.Enter(ComputingContext.Parallel))
{
    var spec1 = s1.TransformToFrequencyDomain();
    var spec2 = s2.TransformToFrequencyDomain(ComputingContext.Simd); // 单次覆盖
    var mean = buffer.Average(); // 走 Parallel 作用域
}
```

### 4. 配置进程默认

```csharp
ComputingContext.ConfigureDefault(ComputingContext.Auto);
```

---

## 已接入 API

### 信号处理

- `ITimeDomainSignal.TransformToFrequencyDomain(ComputingContext?, WindowType?)`
- `FastFourierTransform.Forward / Inverse(..., ComputingContext?)`（实数/复数 span 与 array 重载）
- `TimeDomainCharacteristicOps.GetRms / GetAmplitude / GetAveragePower / ...`
- `ISingleThreadTimeDomainSignal.GetRms(context)` 等扩展（绕过缓存属性）

### 统计

- `Basic.Sum / Average / Variance / StandardDeviation`（`Span<float/double>` 与泛型浮点）
- `IComparableExtension.CompareMax / CompareMin`

### 线性代数

- `Matrix.Multiply(a, b, context)`、`Matrix<T>.Multiply(...)`
- `Matrix.Multiply(vector, result, context)`
- `VectorSpan.Dot / Sum / Norm / Add / Subtract / Axpy / Scale(..., context)`

### 作用域解析（Phase 2 修正）

凡接受 `ComputingContext? context` 的 API，在 `context == null` 时也会调用 `ComputingContext.Resolve(null)`，因此 **`ComputingScope` 对显式传入 `null` 的调用同样生效**（与文档中的解析顺序一致）。无 `context` 参数的旧重载不受影响。

### 张量统计

- `TensorStatistics.MeanAlongAxis / StandardDeviationAlongAxis / NormalizeAlongAxis / MeanAlongDepth`（可选 `context`）
- `Basic.WeightedAverage(values, weights, context)`（泛型浮点）

### 深度学习（Phase 3–4）

- `ComputingContextExecution.ForEach` — 批维度 / 索引并行调度
- `BatchConv2DMath.Forward`、`BatchMaxPool2DMath.Forward`、`BatchFullyConnectedLayer`、`BatchDepthwiseConvolution2DLayer` 前向传播（读取 `ComputingScope` / `Resolve`）
- `BatchConv2DIm2Col.Forward` — im2col + `TensorOps.GemmTransposeRight(..., context)`
- `Trainer.Fit / FitBatched / FitBatchSequential / FitBatchParallelConcat / FitCnnMlp` 可选 `computingContext` 参数
- `MlpTrainingOptions.ComputingContext`
- 遗留单样本层 `Layers.Conv2D / Dense / LinearLayer / MaxPool2D / ReLU / Sigmoid / BatchNorm / JoinLayer / Fusion` — 通道维 `ForEachDepth`（尊重 `ComputingScope`）

### 张量 GEMM（Phase 4）

- `TensorOps.GemmTransposeRight(..., ComputingContext?)` — im2col 卷积 GEMM 行并行

### 特征提取 / MFCC 流水线（Phase 4+）

- `FeatureExtractor.ParallelChunksComputeFrom` / `ParallelComputeFrom(..., ComputingContext?)` — 线程数与分块并行
- `MfccExtractor` 等子类通过 `ParallelComputeFrom(samples, context: ComputingContext.Parallel)` 或外层 `ComputingScope` 统一策略

### CNN + 音频前端（Phase 4+）

- `Trainer.FitCnnMlp(..., computingContext)` — 与 `FitBatched` 相同的作用域安装
- `BatchPreEmphasisLayer` / `BatchStftMagnitudeLayer` / `BatchMelFilterbankLayer` — 批维 `ForEach`（STFT 并行使用每线程 `Stft` 实例）
- `BatchNormLayer` / `BatchBatchNormLayer` — 通道维并行（大数据时）

```csharp
// MFCC 离线特征
using (ComputingScope.Enter(ComputingContext.Parallel))
    var mfcc = extractor.ParallelComputeFrom(samples);

// CNN + Mel 前端训练
trainer.FitCnnMlp(model, loss, opt, batches, epochs, computingContext: ComputingContext.Parallel);
```

---

## 迁移：`FftVersion`（已过时）

以下 API 已标记 `[Obsolete]`，请改用 `ComputingContext`：

| 旧 API | 新 API |
|--------|--------|
| `FftVersion.SIMD` | `ComputingContext.Simd` |
| `FftVersion.Parallel` | `ComputingContext.Parallel` |
| `FftVersion.Normal` | `ComputingContext.Normal` |
| `TransformToFrequencyDomain(window, fftVersion)` | `TransformToFrequencyDomain(context, window)` |
| `FastFourierTransform.Version = ...` | `ComputingScope.Enter(...)` 或 per-call `context` |

无 `context` 参数的指针版 FFT 重载仍使用全局 `Version` 委托；新代码请优先 span/array 重载。

---

## 并行阈值（`ComputingContextExecution`）

| 常量 | 值 | 用途 |
|------|-----|------|
| `ParallelReductionThreshold` | 65536 | Sum、方差、点积等归约 |
| `ParallelMatrixMultiplyThreshold` | 262144 | 矩阵乘 |

---

## 不读 `ComputingContext` 的 API（有意保留）

- `Signal.Rms` / `Amplitude` 等**缓存属性** — 固定 SIMD 路径；需策略感知时请用 `GetRms(context)` 等扩展
- `Matrix operator *`、`values.Sum()` 无参重载 — 走库默认行为；需要时用 `Multiply(..., context)` / `Sum(context)`

## 尚未接入（有意保留或低收益）

- 矩阵分解（SVD / LU / QR）— 无并行热点
- `RealOnlyFFT`、重叠相加滤波器 — 单线程实现
- `Experimental.CurveFitting.NeuralNetwork` — 独立优化路径
- GPU / CUDA — **主包不提供**；见 [GPU 策略说明](Module_GPU_Policy_zh.md)
- 与 `OptimizationMode`（曲线拟合）对齐
- 移除 `FftVersion` 与 `FastFourierTransform.Version`

> **说明**：无 `context` 参数的旧 API 行为不变；仅文档列出的热点会读取 `ComputingContext` / `ComputingScope`。

---

## 未来硬件分类（预留）

主包**当前仅在 CPU 上执行**。下列枚举描述未来扩展面，**尚未**接入 `ComputingContext`。

### `ComputingBackend`

| 值 | 含义 |
|----|------|
| `CPU` | 主机处理器（当前默认） |
| `GPU` | 图形 / 计算 GPU |
| `FPGA` | 现场可编程门阵列 |
| `ASIC` | 专用集成电路 |
| `TPU` | 张量处理单元 |
| `NPU` | 神经网络处理单元 |

### `ComputingMethodPriority`

将后端选择与执行风格对应：`Sequential_Normal`、`Sequential_SIMD`、`Parallel`。

详见 [GPU 策略说明](Module_GPU_Policy_zh.md)。

---

## 验证与测试

Normal / Parallel（及 SIMD）路径的**数值等价性**由测试保障：

| 测试项目 | 内容 |
|----------|------|
| `TESTS/core_module_test` | `ComputingContext_test`：统计、矩阵、VectorSpan、FFT roundtrip、大数组并行 |
| `TESTS/DL_module_test` | `ComputingContext_equivalence_test`：27 项前向/反向/训练/MFCC/前端层 Normal vs Parallel |

运行方式（Release）：

```powershell
dotnet run --project TESTS/core_module_test/core_module_test.csproj -c Release
dotnet run --project TESTS/DL_module_test/DL_module_test.csproj -c Release
```

等价容差：前向/反向 **1e-4**；训练后推理 **5e-3**（浮点累加顺序差异）。
