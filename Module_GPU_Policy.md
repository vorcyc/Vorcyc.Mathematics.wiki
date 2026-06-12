Location: [Home](HOME.md) / [GPU policy](Module_GPU_Policy.md)

# GPU / CUDA policy

**Conclusion (0.9+):** the main `Vorcyc.Mathematics` NuGet package **does not include and does not plan to ship built-in GPU/CUDA acceleration**. ILGPU and experimental `CudaFFT` code have been removed. All numerics run on the **CPU** via [`ComputingContext`](Module_ComputingContext.md).

---

## Removed items

| Item | Notes |
|------|--------|
| NuGet | `ILGPU`, `ILGPU.Algorithms` removed from `dotNET10_Portable` |
| Source | `CudaFFT`, `CudaFastFourierTransform`, `CUDA_FFT` deleted (unmaintained, incorrect results) |
| Public API | No `CudaFFT` types in the main package |
| Tests | `CuFFT_test` removed |

These were never stable public features.

---

## Why the main package drops GPU

### 1. Matches product goals

The core library is **portable .NET** without native GPU drivers. Users should work on CI servers, edge devices, and machines without NVIDIA GPUs using only:

```powershell
dotnet add package Vorcyc.Mathematics
```

### 2. Current workloads fit CPU

Typical 0.9 scenarios (tabular ML, small DL demos, MFCC, examples) do not benefit from GPU once host↔device transfer is included.

### 3. Legacy GPU code was not production-ready

Keeping ILGPU implied GPU support without delivering correct, tested paths.

### 4. Full GPU training on the custom autodiff stack is a separate product

Would require device tensors, kernels, and numerical parity tests at large scope.

---

## Current performance path

Use **CPU policies**:

```csharp
using (ComputingScope.Enter(ComputingContext.Parallel)) { ... }
values.Sum(ComputingContext.Simd);
Matrix.Multiply(a, b, ComputingContext.Parallel);
trainer.FitBatchSequential(..., computingContext: ComputingContext.Parallel);
```

See [ComputingContext manual](Module_ComputingContext.md).

---

## If you need more performance

| Need | Suggestion |
|------|------------|
| Faster FFT on CPU | Optional [`Extensions.FFTW`](Module_Extensions_FFTW.md) |
| Large-model **inference** | Export to ONNX → **ONNX Runtime** (CUDA EP) |
| Large **training** | PyTorch / TensorFlow; this library’s DL stack targets teaching and small models |
| NVIDIA inside this repo | Future **optional extension package** only (see below) |

---

## Possible future direction

GPU support, if ever added, would follow the FFTW pattern:

```
Vorcyc.Mathematics                    ← CPU only
Vorcyc.Mathematics.Extensions.FFTW
Vorcyc.Mathematics.Extensions.*       ← optional native/GPU backends
```

**No GPU extension package exists today.**

---

## Upgrade notes

- Do not reference `CudaFFT` or ILGPU types.
- Use `FastFourierTransform` + `ComputingContext`, or the FFTW extension.
- `ComputingBackend.GPU` enums are placeholders unused at runtime.

---

[Home](HOME.md) · [ComputingContext](Module_ComputingContext.md)
