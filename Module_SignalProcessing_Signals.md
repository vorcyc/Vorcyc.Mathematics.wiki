Location: [Home](HOME.md) / [Signal processing](Module_SignalProcessing.md) / [Signals](Module_SignalProcessing_Signals.md)

# Signal and SignalSegment (0.9)

Primary time-domain APIs:

- `Signal` — pinned samples, FFT, resampling, normalization, slicing via `SignalSegment`
- `TransformToFrequencyDomain(ComputingContext?, WindowType?)`
- `GetRms(ComputingContext?)` and related context-aware metrics

`DiscreteSignal` remains but is marked `[Obsolete]`.

## API reference

See [Signal processing](Module_SignalProcessing.md) and source under `shared projects/SignalProcessing/`.
