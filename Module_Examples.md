Location: [Home](HOME.md) / [Examples](Module_Examples.md)

# Examples

The `Examples/` folder contains **standalone runnable projects** referencing `targets/dotNET10_Portable`. They are **not** shipped on NuGet.

| Project | Path | Modules | Summary |
|---------|------|---------|---------|
| Audio (NAudio) | `Examples/Audio_example/` | DSP, DL, NAudio | WAV I/O, MFCC, train/predict |
| Core | `Examples/Core_example/` | ComputingContext, LA, Stats | Matrix, spans, VectorSpan |
| Machine learning | `Examples/MachineLearning_example/` | ML | Classification, regression, CV |
| Colorization | `Examples/Colorization_example/` | DL, Emgu.CV | ColorNet / ChromaGAN |
| Signal processing | `Examples/SignalProcessing_example/` | DSP | Synth, FFT, filter, MFCC |
| Deep learning | `Examples/DeepLearning_example/` | DL, Experimental | XOR, CNN, audio, serialize |
| Calculus | `Examples/Calculus_example/` | Calculus | Integrate, ODE, roots |

---

## Layout convention

```
Examples/
└── <name>_example/
    ├── <name>_example.csproj
    ├── Program.cs
    └── …
```

Add new examples to `Vorcyc.Mathematics.slnx` and document them here.

---

## Audio_example (NAudio)

End-to-end: **NAudio** read/write WAV → `Signal` → MFCC → `BatchSequential` train/infer.

```powershell
dotnet run --project Examples/Audio_example
dotnet run --project Examples/Audio_example -- prepare
dotnet run --project Examples/Audio_example -- analyze data/class_low/tone_220hz.wav
dotnet run --project Examples/Audio_example -- train --epochs 3000
dotnet run --project Examples/Audio_example -- predict data/class_high/tone_1200hz.wav
```

Extra dependency: **NAudio** 2.2.1.

---

## Core_example

`ComputingContext`, `Matrix.Multiply`, span statistics, `VectorSpan`.

```powershell
dotnet run --project Examples/Core_example
dotnet run --project Examples/Core_example -- matrix
dotnet run --project Examples/Core_example -- context
```

---

## MachineLearning_example

```powershell
dotnet run --project Examples/MachineLearning_example
dotnet run --project Examples/MachineLearning_example -- classify
dotnet run --project Examples/MachineLearning_example -- regression
```

---

## SignalProcessing_example

```powershell
dotnet run --project Examples/SignalProcessing_example
dotnet run --project Examples/SignalProcessing_example -- fft
dotnet run --project Examples/SignalProcessing_example -- mfcc --csv out.csv
dotnet run --project Examples/SignalProcessing_example -- context
```

---

## DeepLearning_example

```powershell
dotnet run --project Examples/DeepLearning_example
dotnet run --project Examples/DeepLearning_example -- batch
dotnet run --project Examples/DeepLearning_example -- cnn
dotnet run --project Examples/DeepLearning_example -- audio
```

---

## Calculus_example

```powershell
dotnet run --project Examples/Calculus_example
dotnet run --project Examples/Calculus_example -- integrate
dotnet run --project Examples/Calculus_example -- ode
```

---

## Colorization_example

Windows + **Emgu.CV** for image I/O. Scenarios: `realistic` (ColorNet), `people` (ChromaGAN).

```powershell
dotnet run --project Examples/Colorization_example -- colorize photo.jpg out.jpg --scenario realistic
```

Export legacy `.HModel` → `.vmdl` via `export colornet|chromagan` subcommands.

---

[Home](HOME.md)
