Location: [Home](HOME.md) / [ComputingContext](Module_ComputingContext.md)

# ComputingContext module

Lightweight **CPU execution policy** for choosing scalar, SIMD, or parallel implementations per call or scope. Covers FFT, statistics, linear algebra, batch deep learning, MFCC/audio frontends, and training entry points.

> **No GPU:** `ComputingContext` schedules CPU work only. See [GPU policy](Module_GPU_Policy.md).

Namespace: `Vorcyc.Mathematics`

---

## Core types

| Type | Description |
|------|-------------|
| `ComputingContext` | Immutable policy (`Normal` / `Simd` / `Parallel` / `Auto`) |
| `ComputingScope` | `AsyncLocal` scope: `using (ComputingScope.Enter(ctx)) { ... }` |
| `CpuExecutionMode` | CPU mode enum |
| `ComputingContextExecution` | Parallel thresholds and worker helpers |

### Resolution order

```
explicit context parameter  >  ComputingContext.Current (scope)  >  Default
```

`context: null` means “unspecified” and follows the chain above — **not** forced scalar.

### Presets

```csharp
ComputingContext.Normal    // scalar
ComputingContext.Simd      // SIMD
ComputingContext.Parallel  // parallel (large data)
ComputingContext.Auto      // heuristic by problem size
ComputingContext.Default   // process default (initially Auto)
```

`Auto` thresholds: ≥1024 → SIMD, ≥16384 → Parallel (`ResolveCpuMode`).

---

## Usage

### Default (no parameter)

```csharp
signal.TransformToFrequencyDomain();
values.Sum();
var c = a * b;
```

### Explicit per call

```csharp
signal.TransformToFrequencyDomain(ComputingContext.Parallel, WindowType.Hamming);
FastFourierTransform.Forward(input, output, ComputingContext.Simd);
var sum = span.Sum(ComputingContext.Parallel);
var product = Matrix.Multiply(a, b, ComputingContext.Parallel);
```

### Scope

```csharp
using (ComputingScope.Enter(ComputingContext.Parallel))
{
    var spec1 = s1.TransformToFrequencyDomain();
    var spec2 = s2.TransformToFrequencyDomain(ComputingContext.Simd); // overrides once
    var mean = buffer.Average(); // uses Parallel from scope
}
```

### Process default

```csharp
ComputingContext.ConfigureDefault(ComputingContext.Auto);
```

---

## Integrated APIs

### Signal processing

- `TransformToFrequencyDomain(ComputingContext?, WindowType?)`
- `FastFourierTransform.Forward / Inverse(..., ComputingContext?)`
- `GetRms(context)` and related time-domain extensions

### Statistics

- `Sum / Average / Variance / StandardDeviation` on spans (with `context`)
- `CompareMax / CompareMin`

### Linear algebra

- `Matrix.Multiply(a, b, context)`, vector multiply, `VectorSpan.Dot / Sum / Norm / Axpy / ...`

### Deep learning

- Batch conv / pool / FC / depthwise **forward** via `ForEach`
- `Trainer.Fit*` optional `computingContext`
- Legacy `Layers.*` channel parallelism

### Feature extraction

- `FeatureExtractor.ParallelComputeFrom(..., context)`
- MFCC and audio frontend batch layers

---

## Parallel thresholds

| Constant | Value | Use |
|----------|------:|-----|
| `ParallelReductionThreshold` | 65536 | Sum, variance, dot products |
| `ParallelMatrixMultiplyThreshold` | 262144 | Matrix multiply |

---

## Not integrated (by design)

- Matrix decompositions (SVD / LU / QR)
- `RealOnlyFFT`, overlap-add filters
- **GPU / CUDA** — [GPU policy](Module_GPU_Policy.md)

Legacy APIs without a `context` parameter keep their previous behavior.

---

## Verification

| Test project | Coverage |
|--------------|----------|
| `TESTS/core_module_test` | `ComputingContext_test` |
| `TESTS/DL_module_test` | `ComputingContext_equivalence_test` (27 cases) |

```powershell
dotnet run --project TESTS/core_module_test/core_module_test.csproj -c Release
dotnet run --project TESTS/DL_module_test/DL_module_test.csproj -c Release
```

Tolerances: forward/backward **1e-4**; post-training inference **5e-3**.

---

## `FftVersion` migration (obsolete)

| Legacy | Replacement |
|--------|-------------|
| `FftVersion.SIMD` | `ComputingContext.Simd` |
| `FftVersion.Parallel` | `ComputingContext.Parallel` |
| `TransformToFrequencyDomain(window, fftVersion)` | `TransformToFrequencyDomain(context, window)` |

---

[Home](HOME.md) · [GPU policy](Module_GPU_Policy.md)
