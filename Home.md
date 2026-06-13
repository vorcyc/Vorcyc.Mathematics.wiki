# Vorcyc.Mathematics

## A high performance math library.

![VMath logo](https://raw.githubusercontent.com/vorcyc/Vorcyc.Mathematics/main/docs/logos/logo1.png "logo")
0.9.0

:ledger:[Full navigation](NavTree.md)

Vorcyc® Mathematics is a .NET-oriented math library designed to leverage the latest .NET features and deliver high-performance, accurate mathematical functions and operations. It is written in C# and can be used in any .NET application.

Main goals:

1. Leverage the latest .NET features for best performance, for example:
	- SIMD-accelerated serial CPU computation, parallel computation, and generic math.
	- Use `Span<T>` instead of arrays for parameters; use `Memory<T>` for fields.
	- Use managed pointers and memory pools to improve performance.
2. Fill gaps in built-in .NET math where common functions are missing.
3. Provide additional mathematical algorithms and operations.

---
  
> ***Targets .NET 10.0 and above.***  
> ***This package targets a minimum of .NET 10.***

---


## Features
- SIMD-accelerated serial CPU computation
- Parallel computation (`ComputingContext`)
- Generic math

**GPU / CUDA policy**: The main package **does not include** GPU acceleration; ILGPU and experimental `CudaFFT` have been removed. Computation runs on the CPU by default (`ComputingContext`). See the dedicated note for rationale, alternatives, and future extension principles.  
:blue_book:[GPU policy](Module_GPU_Policy.md)

## Dependencies
- System.Numerics.Tensors: version 10.0.5  



---

**Core module**: Provides basic math operations, common functions, and extension methods, covering array operations, base conversion, bit math, combinatorics, constants, number mapping, pinnable arrays, random number generation, trigonometry, and various math functions.  
:blue_book:[Manual](Module_Core.md)

---

**ComputingContext**: Lightweight CPU execution policy (scalar / SIMD / parallel / auto), supporting `context` parameters and `ComputingScope`; integrated into FFT, statistics, matrix/vector ops, batch DL, parallel MFCC, Mel audio frontends, and `Trainer.Fit*` training entry points. `FftVersion` is obsolete. Includes numerical equivalence tests (see the manual section "Verification and tests").  
:blue_book:[Manual](Module_ComputingContext.md)

---

***Deep learning module***: **0.9** provides a differentiable training stack: `BatchTensor` (NHWC), `BatchSequential` / `Sequential` model containers, 20+ batch layers (convolution, depthwise, LayerNorm, Dropout, residual/SE, etc.), `Trainer.FitBatchSequential` / `FitCnnMlp`, `IBatchLoss`, Adam/SGD optimizers, and **ModelSerializer v3** (architecture metadata + weights). The legacy static `Layers` class remains.  
:blue_book:[Manual](Module_DeepLearning.md)

---

***Experimental module***: Contains experimental features that may change or be removed in future versions. Includes various Kalman filters, experimental signal processing types (with the signal interface hierarchy `ITimeDomainCharacteristics` / `ITimeDomainSignal` / `ISingleThreadTimeDomainSignal` / `IModifiableTimeDomainSignal`, and types such as `Signal`, `ModifiableTimeDomainSignal`, `FrequencyDomain`, `SignalSegment`), and curve fitting tools (unified via `CurveFitter<T>`, supporting linear, polynomial, exponential, logarithmic, power, sinusoidal, cubic spline interpolation, locally weighted, moving average, nonlinear, Gaussian process, neural network, and Bayesian regression methods, with SIMD optimization).  
:blue_book:[Manual](Module_Experimental.md)

---

**Linear algebra module**: Linear algebra classes and structures with rich operations including basis transformation, linear equation solving, matrix operations, quaternion math, tensor operations, and vector operations for mathematical and scientific computing.  
:blue_book:[Manual](Module_LinearAlgebra.md)

---

***Machine learning module***: **0.9** provides a full tabular learning stack: `IClassifier<T>` / `IRegressor<T>`, classification/regression pipelines, numeric decision trees and random forests, Softmax/logistic regression/Gaussian naive Bayes, `KnnClassifier`, AdaBoost/gradient boosting, standardization and encoding preprocessors, `DataSplit` / `CrossValidation` / `GridSearch`, classification and regression metrics, and Scaler/Softmax JSON persistence. Also includes SVM, KNN regression, clustering (DBSCAN, GMM, KMeans, etc.), dimensionality reduction (PCA, t-SNE, LDA), and various distance metrics. Runnable examples: `Examples/MachineLearning_example/`.  
:blue_book:[Manual](Module_MachineLearning.md)

---

**Signal processing module**: Rich signal processing across audio effects, feature extraction, filtering, Fourier transforms, common operations, signal definition and manipulation, transforms, and window functions. **From 0.9, `Signal` / `SignalSegment` are the primary time-domain APIs** (`float` sample rate, zero-copy slicing, `ReadOnlySpan` hot paths); `DiscreteSignal` remains but is obsolete. See [Signal definition and related operations](Module_SignalProcessing_Signals.md).  
:blue_book:[Manual](Module_SignalProcessing.md)

---

***Numerics module***: Types for numerical computation including integers, floating-point numbers, complex numbers, rationals, fractions, and more. High-precision numeric operations with conversion between numeric types.  
:blue_book:[Manual](Module_Numerics.md)

---

**Statistics module**: Statistical analysis of numeric data across multiple data structures and numeric types. Includes extreme value search, sum, mean, variance, and methods to find max/min values and their indices. Uses hardware acceleration where possible.  
:blue_book:[Manual](Module_Statistics.md)

---

**Calculus module**: Comprehensive tools including limits, integration, derivatives, Taylor series, Fourier series, Runge-Kutta ODE solvers, and Newton-Raphson root finding.  
:blue_book:[Manual](Module_Calculus.md)

---

## Extension packages

***FFTW extension*** (separate NuGet package: `Vorcyc.Mathematics.Extensions.FFTW`): .NET wrapper over the native FFTW library for high-performance discrete Fourier transforms. Supports single- and double-precision 1D / 2D / 3D / N-D complex-to-complex (C2C), real-to-complex (R2C), complex-to-real (C2R), and real-to-real (R2R) transforms. Also includes FFT-based Hilbert transform, envelope computation, and extension methods to convert experimental signal types to the frequency domain.  
:blue_book:[Manual](Module_Extensions_FFTW.md)

---

## Examples

The `Examples/` directory contains standalone runnable projects that demonstrate real-world use of the main library (not published on NuGet). Currently includes: **MachineLearning_example** (classification/regression pipelines); **Colorization_example** (image colorization, Emgu.CV); **SignalProcessing_example** (Signal, FFT, MFCC, filtering, and effects); **DeepLearning_example** (training, serialization, curve fitting); **Calculus_example** (integration, ODEs, root finding, series).  
:blue_book:[Manual](Module_Examples.md)

---
