# Vorcyc.Mathematics

## A high performance math library.

![VMath logo](https://raw.githubusercontent.com/vorcyc/Vorcyc.Mathematics/main/docs/logos/logo1.png "logo")  

0.9.0  
Vorcyc® Mathematics is a .NET math library that targets **.NET 10+**, emphasizing SIMD and parallel CPU performance, accurate numerics, and modular APIs for DSP, deep learning, and classical ML.

---

> **Targets .NET 10.0 and above.**

---

## Features

- SIMD-accelerated CPU execution
- Parallel execution via `ComputingContext`
- Generic math (`INumber`, spans, tensors)
- **No GPU in the main package** — [GPU policy](Module_GPU_Policy.md)

## Dependencies

- System.Numerics.Tensors 10.0.5

---

**Core module** — arrays, constants, RNG, trigonometry, pinnable buffers.  
:blue_book:[Overview](Module_Core.md)

---

**ComputingContext** — CPU execution policy (normal / SIMD / parallel / auto), scopes, and hotspots across FFT, stats, LA, and DL training.  
:blue_book:[Manual](Module_ComputingContext.md)

---

**Deep learning (0.9)** — `BatchTensor` (NHWC), `BatchSequential` / `Sequential`, 20+ batch layers, `Trainer.Fit*`, `ModelSerializer` v3.  
:blue_book:[Overview](Module_DeepLearning.md)

---

**Experimental** — Kalman filters, curve fitting (`CurveFitter<T>`), legacy signal types.  
:blue_book:[Overview](Module_Experimental.md)

---

**Linear algebra** — matrices, vectors, tensors, quaternions, decompositions.  
:blue_book:[Overview](Module_LinearAlgebra.md)

---

**Machine learning (0.9)** — classifiers, regressors, pipelines, trees/forests, boosting, CV, grid search. Example: `Examples/MachineLearning_example/`.  
:blue_book:[Overview](Module_MachineLearning.md)

---

**Signal processing** — **`Signal` / `SignalSegment`** as primary time-domain APIs (0.9); FFT, filters, MFCC, effects.  
:blue_book:[Overview](Module_SignalProcessing.md) · [Signals](Module_SignalProcessing_Signals.md)

---

**Numerics** — extended integer/float/complex/rational types.  
:blue_book:[Overview](Module_Numerics.md)

---

**Statistics** — reductions, distributions, time series, extreme values.  
:blue_book:[Overview](Module_Statistics.md)

---

**Calculus** — integration, derivatives, ODEs, root finding, series.  
:blue_book:[Overview](Module_Calculus.md)

---

## Extension packages

**FFTW** (`Vorcyc.Mathematics.Extensions.FFTW`) — native FFTW bindings for high-performance DFTs.  
:blue_book:[Overview](Module_Extensions_FFTW.md)

---

## Examples

Standalone projects under `Examples/` (not on NuGet):

| Project | Focus |
|---------|--------|
| `Core_example` | ComputingContext, matrix multiply, VectorSpan |
| `SignalProcessing_example` | Signal, FFT, MFCC, filters |
| `DeepLearning_example` | Training, CNN+MLP, serialization |
| `Audio_example` | NAudio WAV I/O, MFCC classifier |
| `MachineLearning_example` | Tabular ML pipelines |
| `Calculus_example` | Integration, ODE, root finding |
| `Colorization_example` | ColorNet / ChromaGAN (Emgu.CV, Windows) |

:blue_book:[Manual](Module_Examples.md)

---
