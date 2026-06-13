# Vorcyc.Mathematics

## A high performance math library.

![VMath logo](https://raw.githubusercontent.com/vorcyc/Vorcyc.Mathematics/main/docs/logos/logo1.png "logo")
0.9.0

:ledger:[完整导航](NavTree_zh.md)

Vorcyc® Mathematics 是一套主要面向.NET的数学库，旨在充分利用.NET的最新特性并提供高性能和准确度的数学函数和运算。它是用C#编写的，可以在任何.NET应用程序中使用。

主要意义有：
1. 充分利用.NET最新特性以获得最佳性能。如：
	- 使用SIMD加速的CPU串行计算、并行计算、泛型数学。
	- 使用 Span&lt;T> 替代 数组作为参数；使用Memory&lt;T> 作为字段。
	- 使用托管指针和内存池以提高性能。
2. 补充.NET内建常用数学函数的不足。
3. 提供额外的数学算法和运算。

---
  
> ***面向.NET版本：.NET 10.0及以上。***  
> ***This package targets a minimum of .NET 10.***

---


## 特性
- SIMD加速的CPU串行计算
- 并行计算（`ComputingContext`）
- 泛型数学

**GPU / CUDA 策略**：主包 **不包含** GPU 加速，已移除 ILGPU 与实验性 `CudaFFT`；默认仅在 CPU 上计算（`ComputingContext`）。原因、替代方案与未来扩展原则见专门说明。  
:blue_book:[GPU 策略说明](Module_GPU_Policy_zh.md)

## 依赖项
- System.Numerics.Tensors: 版本 10.0.5  



---

**核心模块**：本模块提供了基本的数学运算、常用函数和扩展方法，涵盖数组操作、进制转换、位运算、组合数学、常量定义、数值映射、可固定数组、随机数生成、三角运算和多种数学函数。   
:blue_book:[手册](Module_Core_zh.md)

---

**计算上下文（ComputingContext）**：轻量级 CPU 执行策略（标量 / SIMD / 并行 / 自动），支持 `context` 参数与 `ComputingScope`；已接入 FFT、统计、矩阵/向量、批 DL、MFCC 并行、Mel 音频前端及 `Trainer.Fit*` 训练入口。`FftVersion` 已过时。含数值等价性测试（见手册「验证与测试」）。  
:blue_book:[手册](Module_ComputingContext_zh.md)

---

***深度学习模块***：**0.9** 提供可微分训练栈：`BatchTensor`（NHWC）、`BatchSequential` / `Sequential` 模型容器、20+ 批处理层（卷积、Depthwise、LayerNorm、Dropout、残差/SE 等）、`Trainer.FitBatchSequential` / `FitCnnMlp`、`IBatchLoss`、Adam/SGD 优化器，以及 **ModelSerializer v3**（架构元数据 + 权重）。遗留静态 `Layers` 类仍保留。  
:blue_book:[手册](Module_DeepLearning_zh.md)

---

***实验性模块***：包含一些实验性的功能，可能会在未来版本中更改或删除。包括多种卡尔曼滤波器、实验性信号处理类（含信号接口体系 `ITimeDomainCharacteristics` / `ITimeDomainSignal` / `ISingleThreadTimeDomainSignal` / `IModifiableTimeDomainSignal`，`Signal`、`ModifiableTimeDomainSignal`、`FrequencyDomain`、`SignalSegment` 等类型）以及曲线拟合工具（通过 `CurveFitter<T>` 统一入口，支持线性、多项式、指数、对数、幂、正弦、三次样条插值、局部加权、移动平均、非线性、高斯过程、神经网络、贝叶斯等回归方法，支持 SIMD 优化）。  
:blue_book:[手册](Module_Experimental_zh.md)

---

**线性代数模块**：包含多种线性代数类和结构，这些类和结构提供了丰富的线性代数操作和运算方法，如基变换、线性方程组求解、矩阵运算、四元数运算、张量运算和向量运算等，适用于各种数学和科学计算需求。  
:blue_book:[手册](Module_LinearAlgebra_zh.md)

---

***机器学习模块***：**0.9** 提供表格学习完整栈：`IClassifier<T>` / `IRegressor<T>`、分类/回归流水线、数值决策树与随机森林、Softmax/逻辑回归/高斯朴素贝叶斯、`KnnClassifier`、AdaBoost/梯度提升、标准化与编码预处理、`DataSplit` / `CrossValidation` / `GridSearch`、分类与回归评估指标，以及 Scaler/Softmax JSON 持久化。另含 SVM、KNN 回归、聚类（DBSCAN、GMM、KMeans 等）、降维（PCA、t-SNE、LDA）与多种距离度量。可运行示例见 `Examples/MachineLearning_example/`。  
:blue_book:[手册](Module_MachineLearning_zh.md)

---

**信号处理模块**：该模块提供了丰富的信号处理功能，涵盖了音效处理、特征提取、滤波、傅里叶变换、常用操作、信号定义与操作、变换操作和窗函数等多个方面。**0.9 起以 `Signal` / `SignalSegment` 作为时域信号主 API**（`float` 采样率、零拷贝切片、`ReadOnlySpan` 热路径）；`DiscreteSignal` 保留但已标记过时。详见 [信号定义和相关操作](Module_SignalProcessing_Signals_zh.md)。  
:blue_book:[手册](Module_SignalProcessing_zh.md)

---

***数值模块***：本模块提供了多个与数值计算相关的类型。这些类型包括整数、浮点数、复数、有理数、分数等。这些类型提供了高精度的数值计算功能，并且可以与其他数值类型进行转换。  
:blue_book:[手册](Module_Numerics_zh.md)

---

**统计模块**：用于对数值数据进行统计分析，支持多种数据结构和数值类型。它包括查找极值、计算总和、平均值、方差，以及识别最大值和最小值及其索引的方法。该类在可能的情况下利用硬件加速以优化性能。  
:blue_book:[手册](Module_Statistics_zh.md)

---

**微积分模块**：提供了全面的计算工具，包括极限计算、积分计算、导数计算、泰勒级数展开、傅里叶级数展开、龙格-库塔法求解微分方程和牛顿-拉夫逊法求解非线性方程。   
:blue_book:[手册](Module_Calculus_zh.md)

---

## 扩展库

***FFTW 扩展***（独立 NuGet 包：`Vorcyc.Mathematics.Extensions.FFTW`）：基于 FFTW 本地库的 .NET 封装，提供高性能的离散傅里叶变换。支持单精度与双精度的 1D / 2D / 3D / N-D 复数到复数 (C2C)、实数到复数 (R2C)、复数到实数 (C2R) 以及实数到实数 (R2R) 变换。还包括基于 FFT 的希尔伯特变换、包络计算以及将实验性信号类型转换到频域的扩展方法。  
:blue_book:[手册](Module_Extensions_FFTW_zh.md)

---

## 示例

`Examples/` 目录提供独立可运行工程，演示主库在真实任务中的用法（不随 NuGet 发布）。当前包含：**MachineLearning_example**（分类/回归流水线）；**Colorization_example**（图像上色，Emgu.CV）；**SignalProcessing_example**（Signal、FFT、MFCC、滤波与音效）；**DeepLearning_example**（训练、序列化、曲线拟合）；**Calculus_example**（积分、ODE、求根、级数）。  
:blue_book:[手册](Module_Examples_zh.md)

---

