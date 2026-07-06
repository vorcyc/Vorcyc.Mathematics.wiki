
Location: [Home](HOME.md) / [Signal processing module](Module_SignalProcessing.md)

# Signal processing module — Signal Processing Module

This module provides rich signal processing across audio effects, feature extraction, filtering, Fourier transforms, common operations, signal definition and manipulation, transforms, and window functions for a wide range of signal processing tasks.

> **0.9 migration note:** Prefer `Signal` (`Vorcyc.Mathematics.SignalProcessing.Signals`) for time-domain real signals. Filtering, transforms, modulation, feature extraction, effects, and other submodules provide `Signal` overloads; legacy `DiscreteSignal` APIs remain but are `[Obsolete]`. See [Signals](Module_SignalProcessing_Signals.md) and [Operations](Module_SignalProcessing_Operations.md) for operations and extension methods.

> **0.10.1 reorganization:** The Fourier family is consolidated under `Vorcyc.Mathematics.SignalProcessing.Fourier` — `Fft`, `Fft64`, `RealFft`, `RealFft64`, `Stft`, and the shared `FftButterflyFp32` / `FftButterflyFp64` SIMD/parallel kernels all live there now. `RealOnlyFFT_Fp32` has been removed; use `RealFft` (or `Fft` for full complex I/O) instead. See [Fourier transforms](Module_SignalProcessing_Fourier.md).

> Root namespace for all types in this module: `Vorcyc.Mathematics.SignalProcessing`

---

:ledger: Organized into the following categories:
- :bookmark: [Audio effects](Module_SignalProcessing_Effects.md)
- :bookmark: [Feature extractors](Module_SignalProcessing_FeatureExtractors.md)
- :bookmark: [Other audio feature computation](Module_SignalProcessing_Features.md)
- :bookmark: [Filters](Module_SignalProcessing_Filters.md)
- :bookmark: [Fourier transforms](Module_SignalProcessing_Fourier.md)
- :bookmark: [Common operations](Module_SignalProcessing_Operations.md)
- :bookmark: [Signal definition and related operations](Module_SignalProcessing_Signals.md)
- :bookmark: [Transform operations](Module_SignalProcessing_Transforms.md)
- :bookmark: [Window functions](Module_SignalProcessing_Windowing.md)
- :bookmark: [Other](Module_SignalProcessing_Others.md)

---
