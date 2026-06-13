Location: [Home](HOME.md) / [Signal processing](Module_SignalProcessing.md) / [Fourier transform](Module_SignalProcessing_Fourier.md)

# Signal Processing Module
## Fourier Transform

The `Vorcyc.Mathematics.SignalProcessing.Fourier` namespace provides CPU-side Fourier transforms: `FastFourierTransform` (primary path) and `RealOnlyFFT_Fp32` (real-only I/O). `FastFourierTransform` is a static class supporting multiple forward and inverse transforms for real and complex data; `RealOnlyFFT_Fp32` provides magnitude spectrum, power spectrum, and related utilities.

> **0.9+**: Use [`ComputingContext`](Module_ComputingContext.md) to specify FFT execution strategy (`Forward(..., context)` or `ComputingScope`). The `FftVersion` enum and `FastFourierTransform.Version` global property are obsolete.

> **GPU / CUDA**: The main package does not include CUDA FFT (`CudaFFT` / ILGPU removed). See [GPU policy](Module_GPU_Policy.md). For native CPU FFT, see optional [`Extensions.FFTW`](Module_Extensions_FFTW.md).

> All types below are in namespace: Vorcyc.Mathematics.SignalProcessing.Fourier

---

:ledger: Contents  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Fourier.FastFourierTransform class](#vorcycmathematicssignalprocessingfourierfastfouriertransform-class)  
- :bookmark: [Vorcyc.Mathematics.SignalProcessing.Fourier.RealOnlyFFT_Fp32 class](#vorcycmathematicssignalprocessingfourierrealonlyfft_fp32-class)  

---


## Vorcyc.Mathematics.SignalProcessing.Fourier.FastFourierTransform class

`Vorcyc.Mathematics.SignalProcessing.Fourier.FastFourierTransform` is a static class for fast Fourier transform (FFT).

### Properties

No public properties.

### Methods

#### 1. Forward
- `public static bool Forward(float* input, ComplexFp32* output, int N)`
  - Performs forward FFT, converting real input to complex output.
  - Parameters:
    - `input`: Input data, real sequence (time domain).
    - `output`: Transform result, complex sequence.
    - `N`: FFT length.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(float[] input, int offset, out ComplexFp32[] output, int N)`
  - Performs forward FFT, converting real input to complex output.
  - Parameters:
    - `input`: Input data, real sequence (time domain).
    - `offset`: Offset into the input data.
    - `output`: Transform result, complex sequence.
    - `N`: FFT length.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(ReadOnlySpan<float> input, Span<ComplexFp32> output)`
  - Performs forward FFT, converting real input to complex output.
  - Parameters:
    - `input`: Input data, real sequence (time domain).
    - `output`: Transform result, complex sequence.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(ComplexFp32* input, ComplexFp32* output, int N)`
  - Performs forward FFT, converting complex input to complex output.
  - Parameters:
    - `input`: Input data, complex sequence (time domain).
    - `output`: Transform result, complex sequence.
    - `N`: FFT length.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(ReadOnlySpan<ComplexFp32> input, Span<ComplexFp32> output)`
  - Performs forward FFT, converting complex input to complex output.
  - Parameters:
    - `input`: Input data, complex sequence (time domain).
    - `output`: Transform result, complex sequence.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(ComplexFp32[] input, int offset, ComplexFp32[] output, int N)`
  - Performs forward FFT, converting complex input to complex output.
  - Parameters:
    - `input`: Input data, complex sequence (time domain).
    - `offset`: Offset into the input data.
    - `output`: Transform result, complex sequence.
    - `N`: FFT length.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(ComplexFp32* data, int N)`
  - Performs forward FFT, in-place version.
  - Parameters:
    - `data`: Input and output data, complex sequence.
    - `N`: FFT length.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(ComplexFp32[] data, int offset, int N)`
  - Performs forward FFT, in-place version.
  - Parameters:
    - `data`: Input and output data, complex sequence.
    - `offset`: Offset into the data.
    - `N`: FFT length.
  - Returns: Whether the operation succeeded.

- `public static bool Forward(Span<ComplexFp32> data)`
  - Performs forward FFT, in-place version.
  - Parameters:
    - `data`: Input and output data, complex sequence.
  - Returns: Whether the operation succeeded.

#### 2. Inverse
- `public static bool Inverse(ComplexFp32* input, ComplexFp32* output, int N, bool scale = true)`
  - Performs inverse FFT, converting complex input to complex output.
  - Parameters:
    - `input`: Input data, complex sequence (frequency domain).
    - `output`: Transform result, complex sequence (time domain).
    - `N`: Input length.
    - `scale`: Whether to scale; default is true.
  - Returns: Whether the operation succeeded.

- `public static bool Inverse(ComplexFp32[] input, int inOffset, out ComplexFp32[] output, int outOffset, int N, bool scale = true)`
  - Performs inverse FFT, converting complex input to complex output.
  - Parameters:
    - `input`: Input data, complex sequence (frequency domain).
    - `inOffset`: Offset into the input data.
    - `output`: Transform result, complex sequence (time domain).
    - `outOffset`: Offset into the output data.
    - `N`: Input length.
    - `scale`: Whether to scale; default is true.
  - Returns: Whether the operation succeeded.

- `public static bool Inverse(ReadOnlySpan<ComplexFp32> input, Span<ComplexFp32> output, bool scale = true)`
  - Performs inverse FFT, converting complex input to complex output.
  - Parameters:
    - `input`: Input data, complex sequence (frequency domain).
    - `output`: Transform result, complex sequence (time domain).
    - `scale`: Whether to scale; default is true.
  - Returns: Whether the operation succeeded.

- `public static bool Inverse(ComplexFp32* data, int N, bool scale = true)`
  - Performs inverse FFT, in-place version.
  - Parameters:
    - `data`: Input and output data, complex sequence (frequency domain).
    - `N`: Input length.
    - `scale`: Whether to scale; default is true.
  - Returns: Whether the operation succeeded.

- `public static bool Inverse(ComplexFp32[] data, int offset, int N, bool scale = true)`
  - Performs inverse FFT, in-place version.
  - Parameters:
    - `data`: Input and output data, complex sequence (frequency domain).
    - `offset`: Offset into the data.
    - `N`: Input length.
    - `scale`: Whether to scale; default is true.
  - Returns: Whether the operation succeeded.

- `public static bool Inverse(Span<ComplexFp32> data, bool scale = true)`
  - Performs inverse FFT, in-place version.
  - Parameters:
    - `data`: Input and output data, complex sequence (frequency domain).
    - `scale`: Whether to scale; default is true.
  - Returns: Whether the operation succeeded.

### Code example
The following example uses several methods of `FastFourierTransform`, with comments:


```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Fourier;

public class FastFourierTransformExample
{
    public static void Main()
    {
        // Define input signal
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };

        // Perform forward FFT
        FastFourierTransform.Forward(inputSignal, 0, out var forwardOutput, inputSignal.Length);
        Console.WriteLine("Forward FFT Output:");
        foreach (var sample in forwardOutput)
        {
            Console.WriteLine($"Real: {sample.Real}, Imaginary: {sample.Imaginary}");
        }

        // Perform inverse FFT
        FastFourierTransform.Inverse(forwardOutput, 0, out var inverseOutput, 0, forwardOutput.Length);
        Console.WriteLine("Inverse FFT Output:");
        foreach (var sample in inverseOutput)
        {
            Console.WriteLine($"Real: {sample.Real}, Imaginary: {sample.Imaginary}");
        }
    }
}
```



## Vorcyc.Mathematics.SignalProcessing.Fourier.RealOnlyFFT_Fp32 class

`Vorcyc.Mathematics.SignalProcessing.Fourier.RealOnlyFFT_Fp32` implements fast Fourier transform (FFT) with real-only input and output.

### Properties

#### 1. Size
- `public int Size { get; }`
  - Gets the FFT size.

### Methods

#### 1. RealOnlyFFT_Fp32 constructor
- `public RealOnlyFFT_Fp32(int size)`
  - Constructs a `RealOnlyFFT_Fp32` instance with the specified FFT size.
  - Parameters:
    - `size`: FFT size; must be a power of 2.

#### 2. Forward
- `public void Forward(ReadOnlySpan<float> input, Span<ComplexFp32> output)`
  - Performs forward FFT, converting real input to complex output.
  - Parameters:
    - `input`: Real input data.
    - `output`: Complex output data.

- `public ComplexFp32[] Forward(ReadOnlySpan<float> input)`
  - Performs forward FFT, converting real input to complex output.
  - Parameters:
    - `input`: Real input data.
  - Returns: Array of complex output data.

#### 3. Inverse
- `public void Inverse(ReadOnlySpan<ComplexFp32> input, Span<float> output)`
  - Performs inverse FFT, converting complex input to real output.
  - Parameters:
    - `input`: Complex input data.
    - `output`: Real output data.

- `public float[] Inverse(ReadOnlySpan<ComplexFp32> input)`
  - Performs inverse FFT, converting complex input to real output.
  - Parameters:
    - `input`: Complex input data.
  - Returns: Array of real output data.

#### 4. InverseNorm
- `public void InverseNorm(ReadOnlySpan<ComplexFp32> input, Span<float> output)`
  - Performs normalized inverse FFT, converting complex input to real output.
  - Parameters:
    - `input`: Complex input data.
    - `output`: Real output data.

- `public float[] InverseNorm(ReadOnlySpan<ComplexFp32> input)`
  - Performs normalized inverse FFT, converting complex input to real output.
  - Parameters:
    - `input`: Complex input data.
  - Returns: Array of real output data.

#### 5. MagnitudeSpectrum
- `public void MagnitudeSpectrum(ReadOnlySpan<float> samples, Span<float> spectrum, bool normalize = false)`
  - Computes the magnitude spectrum.
  - Parameters:
    - `samples`: Input sample array.
    - `spectrum`: Magnitude spectrum array.
    - `normalize`: Whether to normalize; default is false.

- `public float[] MagnitudeSpectrum(ReadOnlySpan<float> samples, bool normalize = false)`
  - Computes the magnitude spectrum.
  - Parameters:
    - `samples`: Input sample array.
    - `normalize`: Whether to normalize; default is false.
  - Returns: Magnitude spectrum array.

#### 6. PowerSpectrum
- `public void PowerSpectrum(ReadOnlySpan<float> samples, Span<float> spectrum, bool normalize = true)`
  - Computes the power spectrum.
  - Parameters:
    - `samples`: Input sample array.
    - `spectrum`: Power spectrum array.
    - `normalize`: Whether to normalize; default is true.

- `public float[] PowerSpectrum(ReadOnlySpan<float> samples, bool normalize = true)`
  - Computes the power spectrum.
  - Parameters:
    - `samples`: Input sample array.
    - `normalize`: Whether to normalize; default is true.
  - Returns: Power spectrum array.

#### 7. Shift
- `public static void Shift(float[] samples)`
  - Shifts the FFT result.
  - Parameters:
    - `samples`: Input sample array.
  - Exceptions:
    - `ArgumentException`: If the array length is odd.

### Code example
The following example uses several methods of `RealOnlyFFT_Fp32`, with comments:


```csharp
using System;
using Vorcyc.Mathematics.SignalProcessing.Fourier;

public class RealOnlyFFT_Fp32Example
{
    public static void Main()
    {
        // Define FFT size
        int fftSize = 8;

        // Create RealOnlyFFT_Fp32 instance
        var fft = new RealOnlyFFT_Fp32(fftSize);

        // Define input signal
        float[] inputSignal = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f, 0.8f, 0.75f, 0.9f };

        // Perform forward FFT
        var forwardOutput = fft.Forward(inputSignal);
        Console.WriteLine("Forward FFT Output:");
        foreach (var sample in forwardOutput)
        {
            Console.WriteLine($"Real: {sample.Real}, Imaginary: {sample.Imaginary}");
        }

        // Perform inverse FFT
        var inverseOutput = fft.Inverse(forwardOutput);
        Console.WriteLine("Inverse FFT Output:");
        foreach (var sample in inverseOutput)
        {
            Console.WriteLine($"Value: {sample}");
        }

        // Compute magnitude spectrum
        var magnitudeSpectrum = fft.MagnitudeSpectrum(inputSignal);
        Console.WriteLine("Magnitude Spectrum:");
        foreach (var value in magnitudeSpectrum)
        {
            Console.WriteLine($"Value: {value}");
        }

        // Compute power spectrum
        var powerSpectrum = fft.PowerSpectrum(inputSignal);
        Console.WriteLine("Power Spectrum:");
        foreach (var value in powerSpectrum)
        {
            Console.WriteLine($"Value: {value}");
        }
    }
}
```
