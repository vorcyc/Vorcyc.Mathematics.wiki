
Location: [Home](HOME) / [Signal processing module](Module_SignalProcessing)

# Signal processing module — Signal Processing Module

This module provides rich signal processing across audio effects, feature extraction, filtering, Fourier transforms, common operations, signal definition and manipulation, transforms, and window functions for a wide range of signal processing tasks.

> **0.9 migration note:** Prefer `Signal` (`Vorcyc.Mathematics.SignalProcessing.Signals`) for time-domain real signals. Filtering, transforms, modulation, feature extraction, effects, and other submodules provide `Signal` overloads; legacy `DiscreteSignal` APIs remain but are `[Obsolete]`. See [Signals](Module_SignalProcessing_Signals) and [Operations](Module_SignalProcessing_Operations) for operations and extension methods.

> **0.10.1 reorganization:** The Fourier family is consolidated under `Vorcyc.Mathematics.SignalProcessing.Fourier` — `Fft`, `Fft64`, `RealFft`, `RealFft64`, `Stft`, and the shared `FftButterflyFp32` / `FftButterflyFp64` SIMD/parallel kernels all live there now. `RealOnlyFFT_Fp32` has been removed; use `RealFft` (or `Fft` for full complex I/O) instead. See [Fourier transforms](Module_SignalProcessing_Fourier).

> **0.10.7:** Mode decomposition (EMD / EEMD / CEEMDAN / VMD / … / HHT) is under `Transforms.ModeDecomposition`; see [Transform operations](Module_SignalProcessing_Transforms#mode-decomposition).
>
> **0.10.18:** `Fft<T>` / `RealFft<T>` / `HilbertTransform<T>` facades; mode-decomposition sample buffers stay in `T`; filter kernels + FDA in `T` (`IirFilter<T>` / `FirFilter<T>` / `ZiFilter<T>` / `TransferFunction<T>` / `DesignFilter.*<T>` / BiQuad / OnePole / analog prototypes).
>
> **0.10.19:** `Convolver<T>` / `OlaBlockConvolver<T>` / `OlsBlockConvolver<T>` / `ComplexConvolver<T>` and `Operation.Convolve<T>` / `CrossCorrelate<T>` / `BlockConvolve<T>` keep FFT conv / xcorr / block / complex in `T`. Classic float types unchanged (OLA/OLS `IEnumerable<double>` ctors still cast).
>
> **0.10.20:** `TransferFunction.ZpToTf` / `TransferFunction<T>.ZpToTf` treat empty or null zeros/poles as the identity polynomial `[1]`. `new TransferFunction([], poles, gain)` (all-pole) no longer throws `IndexOutOfRangeException`.
>
> **0.11.0:** Welch-family and parametric spectra on `Operation` ([Operations](Module_SignalProcessing_Operations#19-spectral-estimates-0110)), and SISO system identification ([System identification](Module_SignalProcessing_Identification)).
>
> **0.11.1:** [Adaptive filters](Module_SignalProcessing_Filters#adaptive-filters-0111): `RlsFilter` / `NlmsFilter` fixed and 30+ algorithms added (LMS family, RLS / QRD-RLS / least-squares lattice / sliding-window RLS, frequency-domain, complex-valued, multichannel, Volterra and kernel filters, line enhancer, adaptive notch, hum canceller, FxLMS). `ZiFilter.Change` keeps `Tf` in sync, and band-stop designs keep their digits for large attenuations (found while re-checking Chebyshev II).

> **0.11.2:** [Kalman trend filter and smoother](Module_SignalProcessing_Filters#kalman-trend-filter-and-smoother-0112) (`KalmanTrend`, `KalmanTrendFilter`): local-level and local-trend models, missing samples bridged with their uncertainty, an outlier gate that gives way to real level changes, and equivalent-window helpers.
>
> **0.11.3:** [Sine, cosine, square, sawtooth and triangle generators](Module_SignalProcessing_Signals#phase-in-double-0113) compute the phase in double precision. The samples stay `float`. A float phase loses its fraction after about 2^24 samples.

> Root namespace for all types in this module: `Vorcyc.Mathematics.SignalProcessing`

---

:ledger: Organized into the following categories:
- :bookmark: [Audio effects](Module_SignalProcessing_Effects)
- :bookmark: [Feature extractors](Module_SignalProcessing_FeatureExtractors)
- :bookmark: [Other audio feature computation](Module_SignalProcessing_Features)
- :bookmark: [Filters](Module_SignalProcessing_Filters)
- :bookmark: [Fourier transforms](Module_SignalProcessing_Fourier)
- :bookmark: [Common operations](Module_SignalProcessing_Operations)
- :bookmark: [System identification](Module_SignalProcessing_Identification)
- :bookmark: [Signal definition and related operations](Module_SignalProcessing_Signals)
- :bookmark: [Transform operations](Module_SignalProcessing_Transforms)
- :bookmark: [Window functions](Module_SignalProcessing_Windowing)
- :bookmark: [Other](Module_SignalProcessing_Others)

---
