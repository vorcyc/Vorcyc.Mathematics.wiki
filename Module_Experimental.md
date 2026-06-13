Location: [Home](HOME.md) / [Experimental](Module_Experimental.md)

# Experimental module

The `Vorcyc.Mathematics.Experimental.KalmanFilters` namespace includes Kalman filter types: `ExtendedKalmanFilter1D<T>`, `ExtendedKalmanFilter2D<T>`, `InformationFilter1D<T>`, `ParticleFilter1D<T>`, `SquareRootKalmanFilter1D<T>`, `StandardKalmanFilter1D<T>`, `StandardKalmanFilter2D<T>`, and `UnscentedKalmanFilter1D<T>`. These provide filtering for 1D/2D extended Kalman, information, particle, square-root Kalman, standard Kalman, and unscented Kalman filters.




> All types below are in the namespace `Vorcyc.Mathematics.Experimental.KalmanFilters`

:ledger: Contents  
- :bookmark: [ExtendedKalmanFilter1D&lt;T> class](#extendedkalmanfilter1dt-class)
- :bookmark: [ExtendedKalmanFilter2D&lt;T> class](#extendedkalmanfilter2dt-class)
- :bookmark: [InformationFilter1D&lt;T> class](#informationfilter1dt-class)
- :bookmark: [ParticleFilter1D&lt;T> class](#particlefilter1dt-class)
- :bookmark: [SquareRootKalmanFilter1D&lt;T> class](#squarerootkalmanfilter1dt-class)
- :bookmark: [StandardKalmanFilter1D&lt;T> class](#standardkalmanfilter1dt-class)
- :bookmark: [StandardKalmanFilter2D&lt;T> class](#standardkalmanfilter2dt-class)
- :bookmark: [UnscentedKalmanFilter1D&lt;T> class](#unscentedkalmanfilter1dt-class)

---

The `Vorcyc.Mathematics.Experimental.Signals` namespace includes signal-processing interfaces, classes, and structs. `ITimeDomainCharacteristics` defines time-domain feature properties (period, amplitude, total/average power, total/average energy, RMS, zero-crossing rate, entropy). `ITimeDomainSignal` extends `ITimeDomainCharacteristics` with the base time-domain signal contract. `ISingleThreadTimeDomainSignal` provides sample access and resampling for single-threaded use. `IModifiableTimeDomainSignal` adds mutation (append, insert, delete, resample) with async append. `Signal` implements `ISingleThreadTimeDomainSignal` for single-threaded signals with samples, sample rate, frequency transforms, and resampling. `ModifiableTimeDomainSignal` implements `IModifiableTimeDomainSignal` with thread-safe sample edits, lock-protected read/write views, and async batch append. `FrequencyDomain` is a readonly struct for frequency-domain signals (frequency conversion, inverse transform). `SignalSegment` is a readonly struct for signal segments with lazily computed time-domain features and frequency conversion. `SignalGeneratingExtension` generates waveforms (sine, cosine, square, sawtooth, triangle, white/pink noise). `IFrequencyDomain` and `IFrequencyDomainCharacteristics` define frequency-domain properties and spectral features.


> All types below are in the namespace `Vorcyc.Mathematics.Experimental.Signals`

:ledger: Contents  
- :bookmark: [ITimeDomainCharacteristics interface](#itimedomaincharacteristics-interface)
- :bookmark: [ITimeDomainSignal interface](#itimedomainsignal-interface)
- :bookmark: [ISingleThreadTimeDomainSignal interface](#isinglethreadtimedomainsignal-interface)
- :bookmark: [IModifiableTimeDomainSignal interface](#imodifiabletimedomainsignal-interface)
- :bookmark: [IFrequencyDomainCharacteristics interface](#ifrequencydomaincharacteristics-interface)
- :bookmark: [IFrequencyDomain interface](#ifrequencydomain-interface)
- :bookmark: [FrequencyDomain struct](#frequencydomain-struct)
- :bookmark: [Signal class](#signal-class)
- :bookmark: [ModifiableTimeDomainSignal class](#modifiabletimedomainsignal-class)
- :bookmark: [SignalSegment struct](#signalsegment-struct)
- :bookmark: [SignalGeneratingExtension class](#signalgeneratingextension-class)

---

The `Vorcyc.Mathematics.Experimental.CurveFitting` namespace provides curve-fitting methods via the static `CurveFitter<T>` class: linear, polynomial, exponential, logarithmic, power, sinusoidal regression, cubic spline interpolation, LOWESS, moving average, nonlinear regression (Levenberg–Marquardt), Gaussian process regression (GPR), neural-network regression, and Bayesian linear regression. All methods return `FitResult<T>` or `MultiColumnFitResult<T>` with a prediction function, fitted parameters, and mean squared error. Supports SIMD-optimized (`float`/`double`) and standard managed modes.

> All types below are in the namespace `Vorcyc.Mathematics.Experimental.CurveFitting`

:ledger: Contents  
- :bookmark: [CurveFitter&lt;T> class](#curvefittert-class)
- :bookmark: [CurveFittingMethod enum](#curvefittingmethod-enum)
- :bookmark: [FitResult&lt;T> class](#fitresultt-class)
- :bookmark: [SignalFitResult&lt;T> class](#signalfitresultt-class)
- :bookmark: [BayesianFitResult&lt;T> class](#bayesianfitresultt-class)
- :bookmark: [SignalNeuralNetworkOptions class](#signalneuralnetworkoptions-class)
- :bookmark: [SignalNeuralNetworkFeatureMode enum](#signalneuralnetworkfeaturemode-enum)
- :bookmark: [DataRow&lt;T> struct](#datarowt-struct)
- :bookmark: [OptimizationMode enum](#optimizationmode-enum)

> **Namespace note:** Signal types (`Signal`, `SignalSegment`, `ModifiableTimeDomainSignal`, etc.) now live in `Vorcyc.Mathematics.SignalProcessing.Signals` — see [Signal processing — Signals](Module_SignalProcessing_Signals.md). The `Experimental.Signals` section below is **legacy documentation** kept for reference; prefer the SignalProcessing module for new code.

---

> All types below are in the namespace `Vorcyc.Mathematics.Experimental.KalmanFilters`



## ExtendedKalmanFilter1D&lt;T> class
`ExtendedKalmanFilter1D<T>` is a 1D extended Kalman filter.

### Properties

No public properties.

### Constructors

#### 1. ExtendedKalmanFilter1D
- `public ExtendedKalmanFilter1D(T A, T B, T H, T Q, T R, T initialState, T initialP)`
  - Initializes the extended Kalman filter.
  - Parameters:
    - `A`: State transition coefficient.
    - `B`: Control input coefficient.
    - `H`: Observation coefficient.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialP`: Initial estimate error covariance.

### Methods

#### 1. Predict
- `public T Predict(T u, Func<T, T, T> stateTransitionFunc)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
    - `stateTransitionFunc`: State transition function.
  - Returns: Predicted state.

#### 2. Update
- `public T Update(T z, Func<T, T> measurementFunc)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
    - `measurementFunc`: Measurement function.
  - Returns: Updated state estimate.

### Code example
The following example uses  ExtendedKalmanFilter1D&lt;T> with comments:

```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;

public class ExtendedKalmanFilter1DExample
{
    public static void Main()
    {
        // Filter parameters
        var A = 1.0f; var B = 0.5f; var H = 1.0f; var Q = 0.1f; var R = 0.1f; var initialState = 0.0f; var initialP = 1.0f;
        // Create extended Kalman filter
        var ekf = new ExtendedKalmanFilter1D<float>(A, B, H, Q, R, initialState, initialP);

        // Nonlinear state transition
        float NonlinearStateTransitionFunction(float x, float u)
        {
            return x + u;
        }

        // Nonlinear measurement function
        float NonlinearMeasurementFunction(float x)
        {
            return x;
        }

        // Measurement data
        float[] audioSamples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        float[] filteredSamples = new float[audioSamples.Length];

        // Run filter
        for (int i = 0; i < audioSamples.Length; i++)
        {
            var u = 0.0f; // zero control input
            var z = audioSamples[i]; // current measurement

            var predictedState = ekf.Predict(u, NonlinearStateTransitionFunction);
            var updatedState = ekf.Update(z, NonlinearMeasurementFunction);

            filteredSamples[i] = updatedState;
        }

        // Print filtered output
        Console.WriteLine("Filtered Samples:");
        foreach (var sample in filteredSamples)
        {
            Console.WriteLine(sample);
        }
    }
}
```



## ExtendedKalmanFilter2D&lt;T> class
`ExtendedKalmanFilter2D<T>` is a 2D extended Kalman filter.

### Properties

No public properties.

### Constructors

#### 1. ExtendedKalmanFilter2D
- `public ExtendedKalmanFilter2D(Matrix<T> A, Matrix<T> B, Matrix<T> H, Matrix<T> Q, Matrix<T> R, Matrix<T> initialState, Matrix<T> initialP)`
  - Initializes the extended Kalman filter.
  - Parameters:
    - `A`: State transition matrix.
    - `B`: Control input matrix.
    - `H`: Observation matrix.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialP`: Initial estimate error covariance.

### Methods

#### 1. Predict
- `public Matrix<T> Predict(Matrix<T> u, Func<Matrix<T>, Matrix<T>, Matrix<T>> stateTransitionFunc)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
    - `stateTransitionFunc`: State transition function.
  - Returns: Predicted state.

#### 2. Update
- `public Matrix<T> Update(Matrix<T> z, Func<Matrix<T>, Matrix<T>> measurementFunc)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
    - `measurementFunc`: Measurement function.
  - Returns: Updated state estimate.

### Code example
The following example uses  ExtendedKalmanFilter2D&lt;T> with comments:


```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;
using Vorcyc.Mathematics.LinearAlgebra;

public class ExtendedKalmanFilter2DExample
{
    public static void Main()
    {
        // Filter parameters
        var A = new Matrix<float>(new float[,] { { 1, 0 }, { 0, 1 } }); 
        var B = new Matrix<float>(new float[,] { { 0.5f }, { 1 } }); 
        var H = new Matrix<float>(new float[,] { { 1, 0 }, { 0, 1 } }); 
        var Q = new Matrix<float>(new float[,] { { 0.1f, 0 }, { 0, 0.1f } });
        var R = new Matrix<float>(new float[,] { { 0.1f, 0 }, { 0, 0.1f } }); 
        var initialState = new Matrix<float>(new float[,] { { 0 }, { 0 } }); 
        var initialP = new Matrix<float>(new float[,] { { 1, 0 }, { 0, 1 } });
        // Create extended Kalman filter
        var ekf = new ExtendedKalmanFilter2D<float>(A, B, H, Q, R, initialState, initialP);

        // Nonlinear state transition
        Matrix<float> NonlinearStateTransitionFunction(Matrix<float> x, Matrix<float> u)
        {
            return x + u;
        }

        // Nonlinear measurement function
        Matrix<float> NonlinearMeasurementFunction(Matrix<float> x)
        {
            return x;
        }

        // Measurement data
        var u = new Matrix<float>(new float[,] { { 1 } });
        var z = new Matrix<float>(new float[,] { { 1 }, { 1 } });

        // Prediction step
        var predictedState = ekf.Predict(u, NonlinearStateTransitionFunction);

        // Update step
        var updatedState = ekf.Update(z, NonlinearMeasurementFunction);

        // Print filtered output
        Console.WriteLine("Predicted State:");
        PrintMatrix(predictedState);

        Console.WriteLine("Updated State:");
        PrintMatrix(updatedState);
    }

    private static void PrintMatrix(Matrix<float> matrix)
    {
        for (int i = 0; i < matrix.Rows; i++)
        {
            for (int j = 0; j < matrix.Columns; j++)
            {
                Console.Write($"{matrix[i, j]} ");
            }
            Console.WriteLine();
        }
    }
}
```


## InformationFilter1D&lt;T> class
`InformationFilter1D<T>` is a 1D information filter.

### Properties

No public properties.

### Constructors

#### 1. InformationFilter1D
- `public InformationFilter1D(T A, T B, T H, T Q, T R, T initialState, T initialInformationMatrix)`
  - Initializes the information filter.
  - Parameters:
    - `A`: State transition coefficient.
    - `B`: Control input coefficient.
    - `H`: Observation coefficient.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialInformationMatrix`: Initial information matrix.

### Methods

#### 1. Predict
- `public T Predict(T u)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
  - Returns: Predicted state.

#### 2. Update
- `public T Update(T z)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
  - Returns: Updated state estimate.

### Code example
The following example uses  InformationFilter1D&lt;T> with comments:

```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;

public class InformationFilter1DExample
{
    public static void Main()
    {
        // Filter parameters
        var A = 1.0f;
        var B = 0.5f;
        var H = 1.0f;
        var Q = 0.1f;
        var R = 0.1f;
        var initialState = 0.0f;
        var initialInformationMatrix = 1.0f;
        // Create information filter
        var infoFilter = new InformationFilter1D<float>(A, B, H, Q, R, initialState, initialInformationMatrix);

        // Measurement data
        float[] audioSamples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        float[] filteredSamples = new float[audioSamples.Length];

        // Run filter
        for (int i = 0; i < audioSamples.Length; i++)
        {
            var u = 0.0f; // zero control input
            var z = audioSamples[i]; // current measurement

            var predictedState = infoFilter.Predict(u);
            var updatedState = infoFilter.Update(z);

            filteredSamples[i] = updatedState;
        }

        // Print filtered output
        Console.WriteLine("Filtered Samples:");
        foreach (var sample in filteredSamples)
        {
            Console.WriteLine(sample);
        }
    }
}
```


## ParticleFilter1D&lt;T> class
`ParticleFilter1D<T>` is a 1D particle filter.

### Properties

No public properties.

### Constructors

#### 1. ParticleFilter1D
- `public ParticleFilter1D(int numParticles, T initialState, T initialStateStdDev, T processNoiseStdDev, T measurementNoiseStdDev)`
  - Initializes the particle filter.
  - Parameters:
    - `numParticles`: Number of particles.
    - `initialState`: Initial state estimate.
    - `initialStateStdDev`: Initial state standard deviation.
    - `processNoiseStdDev`: Process noise standard deviation.
    - `measurementNoiseStdDev`: Measurement noise standard deviation.

### Methods

#### 1. Predict
- `public void Predict(T u)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.

#### 2. Update
- `public void Update(T z)`
  - Update step.
  - Parameters:
    - `z`: Measurement.

#### 3. Estimate
- `public T Estimate()`
  - Estimates current state.
  - Returns: Current state estimate.

### Code example
The following example uses  ParticleFilter1D&lt;T> with comments:

```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;
public class ParticleFilter1DExample
{
    public static void Main()
    { // Filter parameters
        var numParticles = 1000;
        var initialState = 0.0f;
        var initialStateStdDev = 1.0f;
        var processNoiseStdDev = 0.1f;
        var measurementNoiseStdDev = 0.1f;
        // Create particle filter
        var pf = new ParticleFilter1D<float>(numParticles, initialState, initialStateStdDev, processNoiseStdDev, measurementNoiseStdDev);

        // Measurement data
        float[] audioSamples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        float[] filteredSamples = new float[audioSamples.Length];

        // Run filter
        for (int i = 0; i < audioSamples.Length; i++)
        {
            var u = 0.0f; // zero control input
            var z = audioSamples[i]; // current measurement

            pf.Predict(u);
            pf.Update(z);

            filteredSamples[i] = pf.Estimate();
        }

        // Print filtered output
        Console.WriteLine("Filtered Samples:");
        foreach (var sample in filteredSamples)
        {
            Console.WriteLine(sample);
        }
    }
}
```
## SquareRootKalmanFilter1D&lt;T> class
`SquareRootKalmanFilter1D<T>` is a 1D square-root Kalman filter.

### Properties

No public properties.

### Constructors

#### 1. SquareRootKalmanFilter1D
- `public SquareRootKalmanFilter1D(T A, T B, T H, T Q, T R, T initialState, T initialS)`
  - Initializes the square-root Kalman filter.
  - Parameters:
    - `A`: State transition coefficient.
    - `B`: Control input coefficient.
    - `H`: Observation coefficient.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialS`: Square root of initial estimate error covariance。

### Methods

#### 1. Predict
- `public T Predict(T u)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
  - Returns: Predicted state.

#### 2. Update
- `public T Update(T z)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
  - Returns: Updated state estimate.

### Code example
The following example uses  SquareRootKalmanFilter1D&lt;T> with comments:
```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;
public class SquareRootKalmanFilter1DExample
{
    public static void Main()
    { // Filter parameters
      var A = 1.0f;
        var B = 0.5f;
        var H = 1.0f;
        var Q = 0.1f;
        var R = 0.1f;
        var initialState = 0.0f;
        var initialS = 1.0f;
      // Create square-root Kalman filter
        var srkf = new SquareRootKalmanFilter1D<float>(A, B, H, Q, R, initialState, initialS);

        // Measurement data
        float[] audioSamples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        float[] filteredSamples = new float[audioSamples.Length];

        // Run filter
        for (int i = 0; i < audioSamples.Length; i++)
        {
            var u = 0.0f; // zero control input
            var z = audioSamples[i]; // current measurement

            var predictedState = srkf.Predict(u);
            var updatedState = srkf.Update(z);

            filteredSamples[i] = updatedState;
        }

        // Print filtered output
        Console.WriteLine("Filtered Samples:");
        foreach (var sample in filteredSamples)
        {
            Console.WriteLine(sample);
        }
    }
}
```
## StandardKalmanFilter1D&lt;T> class
Vorcyc.Mathematics.Experimental.KalmanFilters.StandardKalmanFilter1D&lt;T> is a 1D standard Kalman filter。

### Properties

No public properties.

### Constructors

#### 1. StandardKalmanFilter1D
- `public StandardKalmanFilter1D(T A, T B, T H, T Q, T R, T initialState, T initialP)`
  - Initializes the Kalman filter.
  - Parameters:
    - `A`: State transition coefficient.
    - `B`: Control input coefficient.
    - `H`: Observation coefficient.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialP`: Initial estimate error covariance.

### Methods

#### 1. Predict
- `public T Predict(T u)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
  - Returns: Predicted state.

#### 2. Update
- `public T Update(T z)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
  - Returns: Updated state estimate.

### Code example
The following example uses  StandardKalmanFilter1D&lt;T> with comments:

```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;
public class StandardKalmanFilter1DExample
{
    public static void Main()
    {
        // Filter parameters
        var A = 1.0f;
        var B = 0.5f;
        var H = 1.0f;
        var Q = 0.1f;
        var R = 0.1f;
        var initialState = 0.0f;
        var initialP = 1.0f;
        // Create Kalman filter
        var kf = new StandardKalmanFilter1D<float>(A, B, H, Q, R, initialState, initialP);

        // Measurement data
        float[] audioSamples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        float[] filteredSamples = new float[audioSamples.Length];

        // Run filter
        for (int i = 0; i < audioSamples.Length; i++)
        {
            var u = 0.0f; // zero control input
            var z = audioSamples[i]; // current measurement

            var predictedState = kf.Predict(u);
            var updatedState = kf.Update(z);

            filteredSamples[i] = updatedState;
        }

        // Print filtered output
        Console.WriteLine("Filtered Samples:");
        foreach (var sample in filteredSamples)
        {
            Console.WriteLine(sample);
        }
    }
}
```
## StandardKalmanFilter2D&lt;T> class
Vorcyc.Mathematics.Experimental.KalmanFilters.StandardKalmanFilter2D&lt;T> is a 2D standard Kalman filter。

### Properties

No public properties.

### Constructors

#### 1. StandardKalmanFilter2D
- `public StandardKalmanFilter2D(Matrix<T> A, Matrix<T> B, Matrix<T> H, Matrix<T> Q, Matrix<T> R, Matrix<T> initialState, Matrix<T> initialP)`
  - Initializes the Kalman filter.
  - Parameters:
    - `A`: State transition matrix.
    - `B`: Control input matrix.
    - `H`: Observation matrix.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialP`: Initial estimate error covariance.

### Methods

#### 1. Predict
- `public Matrix<T> Predict(Matrix<T> u)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
  - Returns: Predicted state.

#### 2. Update
- `public Matrix<T> Update(Matrix<T> z)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
  - Returns: Updated state estimate.

### Code example
The following example uses  StandardKalmanFilter2D&lt;T> with comments:

```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;
using Vorcyc.Mathematics.LinearAlgebra;

public class StandardKalmanFilter2DExample
{
    public static void Main()
    { 
        // Filter parameters
        var A = new Matrix<float>(new float[,] { { 1, 0 }, { 0, 1 } });
        var B = new Matrix<float>(new float[,] { { 0.5f }, { 1 } });
        var H = new Matrix<float>(new float[,] { { 1, 0 }, { 0, 1 } });
        var Q = new Matrix<float>(new float[,] { { 0.1f, 0 }, { 0, 0.1f } });
        var R = new Matrix<float>(new float[,] { { 0.1f, 0 }, { 0, 0.1f } });
        var initialState = new Matrix<float>(new float[,] { { 0 }, { 0 } });
        var initialP = new Matrix<float>(new float[,] { { 1, 0 }, { 0, 1 } });
        // Create Kalman filter
        var kf = new StandardKalmanFilter2D<float>(A, B, H, Q, R, initialState, initialP);

        // Measurement data
        var u = new Matrix<float>(new float[,] { { 1 } });
        var z = new Matrix<float>(new float[,] { { 1 }, { 1 } });

        // Prediction step
        var predictedState = kf.Predict(u);

        // Update step
        var updatedState = kf.Update(z);

        // Print filtered output
        Console.WriteLine("Predicted State:");
        PrintMatrix(predictedState);

        Console.WriteLine("Updated State:");
        PrintMatrix(updatedState);
    }

    private static void PrintMatrix(Matrix<float> matrix)
    {
        for (int i = 0; i < matrix.Rows; i++)
        {
            for (int j = 0; j < matrix.Columns; j++)
            {
                Console.Write($"{matrix[i, j]} ");
            }
            Console.WriteLine();
        }
    }
}
```

## UnscentedKalmanFilter1D&lt;T> class
Vorcyc.Mathematics.Experimental.KalmanFilters.UnscentedKalmanFilter1D&lt;T> is a 1D unscented Kalman filter。

### Properties

No public properties.

### Constructors

#### 1. UnscentedKalmanFilter1D
- `public UnscentedKalmanFilter1D(T A, T B, T H, T Q, T R, T initialState, T initialP)`
  - Initializes the unscented Kalman filter.
  - Parameters:
    - `A`: State transition coefficient.
    - `B`: Control input coefficient.
    - `H`: Observation coefficient.
    - `Q`: Process noise covariance.
    - `R`: Measurement noise covariance.
    - `initialState`: Initial state estimate.
    - `initialP`: Initial estimate error covariance.

### Methods

#### 1. Predict
- `public T Predict(T u, Func<T, T, T> stateTransitionFunc)`
  - Prediction step.
  - Parameters:
    - `u`: Control input.
    - `stateTransitionFunc`: State transition function.
  - Returns: Predicted state.

#### 2. Update
- `public T Update(T z, Func<T, T> measurementFunc)`
  - Update step.
  - Parameters:
    - `z`: Measurement.
    - `measurementFunc`: Measurement function.
  - Returns: Updated state estimate.

### Code example
The following example uses  UnscentedKalmanFilter1D&lt;T> with comments:
```csharp
using System;
using Vorcyc.Mathematics.Experimental.KalmanFilters;
public class UnscentedKalmanFilter1DExample
{
    public static void Main()
    { 
        // Filter parameters
        var A = 1.0f;
        var B = 0.5f;
        var H = 1.0f;
        var Q = 0.1f;
        var R = 0.1f;
        var initialState = 0.0f;
        var initialP = 1.0f;
        // Create unscented Kalman filter
        var ukf = new UnscentedKalmanFilter1D<float>(A, B, H, Q, R, initialState, initialP);

        // Nonlinear state transition
        float NonlinearStateTransitionFunction(float x, float u)
        {
            return x + u;
        }

        // Nonlinear measurement function
        float NonlinearMeasurementFunction(float x)
        {
            return x;
        }

        // Measurement data
        float[] audioSamples = { 0.5f, 0.6f, 0.55f, 0.7f, 0.65f };
        float[] filteredSamples = new float[audioSamples.Length];

        // Run filter
        for (int i = 0; i < audioSamples.Length; i++)
        {
            var u = 0.0f; // zero control input
            var z = audioSamples[i]; // current measurement

            var predictedState = ukf.Predict(u, NonlinearStateTransitionFunction);
            var updatedState = ukf.Update(z, NonlinearMeasurementFunction);

            filteredSamples[i] = updatedState;
        }

        // Print filtered output
        Console.WriteLine("Filtered Samples:");
        foreach (var sample in filteredSamples)
        {
            Console.WriteLine(sample);
        }
    }
}
```

---

> All types below are in the namespace `Vorcyc.Mathematics.Experimental.Signals`

## ITimeDomainCharacteristics interface
`Vorcyc.Mathematics.Experimental.Signals.ITimeDomainCharacteristics` defines time-domain feature properties for statistical/structural analysis。

### Properties

| Property | Type | Description |
|------|------|------|
| `Period` | `float` | Signal period |
| `Amplitude` | `float` | Signal amplitude (max − min) |
| `TotalPower` | `float` | Total power (sum of squared samples) |
| `AveragePower` | `float` | Average power (sum of squares / count) |
| `TotalEnergy` | `float` | Total energy (same as total power) |
| `AverageEnergy` | `float` | Average energy (mean squared sample) |
| `Rms` | `float` | RMS (sqrt of average energy) |
| `ZeroCrossingRate` | `float` | Zero-crossing rate in [0, 1] |
| `Entropy` | `float` | Normalized Shannon entropy in [0, 1] |

### Methods

#### 1. GetEntropy
- `float GetEntropy(int binCount = 32)`
  - Computes Shannon entropy with given bin count.
  - Parameters:
    - `binCount`: Bin count for histogram; default 32。
  - Returns: Computed entropy.

---

## ITimeDomainSignal interface
`Vorcyc.Mathematics.Experimental.Signals.ITimeDomainSignal` extends `ITimeDomainCharacteristics` with the base time-domain contract。

### Properties

| Property | Type | Description |
|------|------|------|
| `Duration` | `TimeSpan` | Signal duration |
| `SamplingRate` | `float` | Sample rate |
| `Length` | `int` | Signal length |

### Methods

#### 1. NotifySamplesModified
- `void NotifySamplesModified()`
  - Call after modifying samples to notify the signal.

#### 2. TransformToFrequencyDomain
- `FrequencyDomain TransformToFrequencyDomain(WindowType? window = null, FftVersion fftVersion = FftVersion.Normal)`
  - Transforms time-domain signal to frequency domain.
  - Parameters:
    - `window`: Optional window type。
    - `fftVersion`: FFT execution mode; default `FftVersion.Normal`。
  - Returns: `FrequencyDomain` object.

---

## ISingleThreadTimeDomainSignal interface
`Vorcyc.Mathematics.Experimental.Signals.ISingleThreadTimeDomainSignal` extends `ITimeDomainSignal` with single-threaded sample access。

### Properties

| Property | Type | Description |
|------|------|------|
| `Samples` | `Span<float>` | Signal sample data |

### Methods

#### 1. Resample
- `Signal Resample(int destnationSamplingRate, FirFilter? filter = null, int order = 15)`
  - Resamples signal to a new sample rate.
  - Parameters:
    - `destnationSamplingRate`: Target sample rate。
    - `filter`: Optional FIR filter。
    - `order`: Filter order; default 15。
  - Returns: Resampled `Signal`.

---

## IModifiableTimeDomainSignal interface
`Vorcyc.Mathematics.Experimental.Signals.IModifiableTimeDomainSignal` extends `ITimeDomainSignal` with runtime mutation: append, insert, delete, resample。

### Properties

| Property | Type | Description |
|------|------|------|
| `Samples` | `ModifiableTimeDomainSignal.LockedSamplesView` | Lock-protected sample view |

### Methods

| Method | Description |
|------|------|
| `AppendAsync(float[], CancellationToken)` | Async append samples (callable from other threads) |
| `FlushPendingAppends()` | Flush pending appends; returns count appended |
| `Insert(int, float[])` | Insert samples at index |
| `Insert(TimeSpan, float[])` | Insert samples at time |
| `RemoveRange(int, int)` | Remove samples from index |
| `RemoveRange(TimeSpan, TimeSpan)` | Remove samples in time range |
| `Resample(int, FirFilter?, int)` | Resample; returns `ModifiableTimeDomainSignal` |

---

## IFrequencyDomainCharacteristics interface
`Vorcyc.Mathematics.Experimental.Signals.IFrequencyDomainCharacteristics` defines common frequency-domain analysis properties。

### Properties

| Property | Type | Description |
|------|------|------|
| `Magnitudes` | `float[]` | Frequency-domain magnitude array |
| `Centroid` | `float` | Spectral centroid |
| `Frequency` | `float` | Frequency-domain signal frequency |
| `Phases` | `float[]` | Frequency-domain phase array |
| `AngularVelocities` | `float[]` | Angular velocities from phase |

---

## IFrequencyDomain interface
`Vorcyc.Mathematics.Experimental.Signals.IFrequencyDomain` extends `IFrequencyDomainCharacteristics` with the full frequency-domain contract。

### Properties

| Property | Type | Description |
|------|------|------|
| `Offset` | `int` | FFT offset in time-domain signal |
| `TransformLength` | `int` | FFT length (power of 2) |
| `ActualLength` | `int` | Actual valid data length |
| `Resolution` | `float` | Frequency resolution |
| `WindowApplied` | `WindowType?` | Window type applied |
| `Result` | `ComplexFp32[]` | Complex FFT result array |
| `Signal` | `ITimeDomainSignal` | Associated time-domain signal |

### Methods

#### 1. Inverse
- `void Inverse()`
  - Inverse FFT; writes result back to original time-domain samples.

---

## FrequencyDomain struct

`Vorcyc.Mathematics.Experimental.Signals.FrequencyDomain` is a **readonly struct** implementing `IFrequencyDomain` for frequency-domain signals; wraps FFT results, window info, and computed features。

### Properties

#### 1. Offset
- `public int Offset { get; }`
  - Gets frequency-domain start offset in original data.

#### 2. ActualLength
- `public int ActualLength { get; }`
  - Gets unpadded length (actual valid data length).

#### 3. TransformLength
- `public int TransformLength { get; }`
  - Gets FFT length (power of 2; usually > `ActualLength`).

#### 4. Resolution
- `public float Resolution { get; }`
  - Gets Frequency resolution。

#### 5. WindowApplied
- `public WindowType? WindowApplied { get; }`
  - Gets the window type used for FFT.

#### 6. Result
- `public ComplexFp32[] Result { get; }`
  - Gets frequency-domain signal (FFT result).

#### 7. Signal
- `public ITimeDomainSignal Signal { get; }`
  - Gets associated real signal.

#### 8. Magnitudes
- `public float[] Magnitudes { get; }`
  - Magnitude from half spectrum (discards mirror).

#### 9. Centroid
- `public float Centroid { get; }`
  - Centroid from half spectrum (discards mirror).

#### 10. Frequency
- `public float Frequency { get; }`
  - Frequency from full complex spectrum.

#### 11. Phases
- `public float[] Phases { get; }`
  - Phase from half spectrum (discards mirror).

#### 12. AngularVelocities
- `public float[] AngularVelocities { get; }`
  - Angular velocity from complex phase.

#### 13. PowerSpectralDensity
- `public float[] PowerSpectralDensity { get; }`
  - Gets power spectral density.

### Methods

#### 1. IndexToFrequency
- `public static float IndexToFrequency(int index, int samplingRate, int fftLen)`
  - Converts index to frequency.
- `public float IndexToFrequency(int index)`
  - Converts index to frequency (instance method).

#### 2. FrequencyToIndex
- `public int FrequencyToIndex(float frequency)`
  - Converts frequency to index.

#### 3. Inverse
- `public void Inverse()`
  - Inverse FFT; writes result back to signal samples.

### Code example
```csharp
using System;
using Vorcyc.Mathematics.Experimental.Signals;
using Vorcyc.Mathematics.SignalProcessing.Windowing;

public class FrequencyDomainExample
{
    public static void Main()
    {
        // Time-domain signal
        var signal = new Signal(1000, 44100);
        signal.GenerateWave(WaveShape.Sine, 440, Behaviour.Replace);

        // Transform to frequency domain
        var frequencyDomain = signal.TransformToFrequencyDomain(WindowType.Hamming);

        // Print frequency-domain properties
        Console.WriteLine($"ActualLength: {frequencyDomain.ActualLength}");
        Console.WriteLine($"TransformLength: {frequencyDomain.TransformLength}");
        Console.WriteLine($"Resolution: {frequencyDomain.Resolution}");
        Console.WriteLine($"Centroid: {frequencyDomain.Centroid}");
        Console.WriteLine($"Frequency: {frequencyDomain.Frequency}");
    }
}
```

---

## Signal class
`Vorcyc.Mathematics.Experimental.Signals.Signal` represents a single-threaded time-domain signal; implements `ISingleThreadTimeDomainSignal`, `ICloneable<Signal>`, `IDisposable`, `IEquatable<Signal>`; uses `POHBuffer<float>` internally。

### Properties

#### 1. Samples
- `public Span<float> Samples { get; }`
  - Gets signal sample array.

#### 2. SamplingRate
- `public float SamplingRate { get; }`
  - Gets sample rate.

#### 3. Duration
- `public TimeSpan Duration { get; }`
  - Gets signal duration.

#### 4. Length
- `public int Length { get; }`
  - Gets signal length.

#### 5. Amplitude
- `public float Amplitude { get; }`
  - Gets signal amplitude (max − min).

#### 6. Period
- `public float Period { get; }`
  - Gets signal period (inverse of sample rate).

#### 7. TotalPower
- `public float TotalPower { get; }`
  - Gets total power (sum of squared samples).

#### 8. AveragePower
- `public float AveragePower { get; }`
  - Gets average power (sum of squares / count).

#### 9. TotalEnergy
- `public float TotalEnergy { get; }`
  - Gets total energy (sum of squared samples).

#### 10. AverageEnergy
- `public float AverageEnergy { get; }`
  - Gets average energy (mean squared sample).

#### 11. Rms
- `public float Rms { get; }`
  - Gets signal RMS.

#### 12. ZeroCrossingRate
- `public float ZeroCrossingRate { get; }`
  - Gets zero-crossing rate.

#### 13. Entropy
- `public float Entropy { get; }`
  - Gets normalized Shannon entropy.

#### 14. UnderlyingBuffer
- `public POHBuffer<float> UnderlyingBuffer { get; }`
  - Gets underlying pinned buffer.

### Constructors

#### 1. Signal(int sampleCount, float samplingRate)
- Initializes signal from sample count and rate。

#### 2. Signal(TimeSpan duration, float samplingRate)
- Initializes signal from duration and sample rate。

### Methods

#### 1. Clone
- `public Signal Clone()`
  - Creates a copy of the signal.

#### 2. TransformToFrequencyDomain
- `public FrequencyDomain TransformToFrequencyDomain(WindowType? window = null, FftVersion fftVersion = FftVersion.Normal)`
  - Transforms time-domain signal to frequency domain.

#### 3. Resample
- `public Signal Resample(int destnationSamplingRate, FirFilter? filter = null, int order = 15)`
  - Resamples signal.

#### 4. Indexer
- `public float this[int index] { get; set; }`
  - Gets or sets sample at index.

- `public SignalSegment? this[int start, int length, bool throwException = false] { get; }`
  - Gets sub-segment by index range.

- `public SignalSegment? this[TimeSpan startTime, TimeSpan duration, bool throwException = false] { get; }`
  - Gets sub-segment by time range.

#### 5. Operators
- `+`, `-`, `*`, `/` operators support `Signal` with `float` and `Signal` with `Signal`。

### Code example
```csharp
using System;
using Vorcyc.Mathematics.Experimental.Signals;
using Vorcyc.Mathematics.SignalProcessing.Windowing;

public class SignalExample
{
    public static void Main()
    {
        // Create signal (1000 samples, 44100 Hz)
        var signal = new Signal(1000, 44100);

        // Generate sine wave
        signal.GenerateWave(WaveShape.Sine, 440, Behaviour.Replace);

        // Print time-domain properties
        Console.WriteLine($"Duration: {signal.Duration}");
        Console.WriteLine($"Length: {signal.Length}");
        Console.WriteLine($"Amplitude: {signal.Amplitude}");
        Console.WriteLine($"TotalPower: {signal.TotalPower}");
        Console.WriteLine($"AveragePower: {signal.AveragePower}");
        Console.WriteLine($"Rms: {signal.Rms}");
        Console.WriteLine($"ZeroCrossingRate: {signal.ZeroCrossingRate}");
        Console.WriteLine($"Entropy: {signal.Entropy}");

        // Transform to frequency domain
        var frequencyDomain = signal.TransformToFrequencyDomain(WindowType.Hamming);
        Console.WriteLine($"Frequency: {frequencyDomain.Frequency}");

        // Resample
        var resampled = signal.Resample(22050);
        Console.WriteLine($"Resampled Length: {resampled.Length}");

        signal.Dispose();
    }
}
```

---

## ModifiableTimeDomainSignal class
`Vorcyc.Mathematics.Experimental.Signals.ModifiableTimeDomainSignal` supports thread-safe runtime sample edits; implements `IModifiableTimeDomainSignal` and `IDisposable` with lock-protected views, async append (Channel), and batch flush。

### Constructors

#### 1. ModifiableTimeDomainSignal(int sampleCount, float samplingRate)
- Initializes from sample count and rate。

#### 2. ModifiableTimeDomainSignal(TimeSpan duration, float samplingRate)
- Initializes from duration and sample rate。

### Properties

Similar to `Signal`; includes `Samples`(returns `LockedSamplesView`)、`SamplingRate`、`Duration`、`Length`，and all `ITimeDomainCharacteristics` properties。

### Methods

| Method | Description |
|------|------|
| `AppendAsync(float[], CancellationToken)` | Async append samples (thread-safe) |
| `FlushPendingAppends()` | Flush pending appends |
| `Insert(int, float[])` | Insert at index |
| `Insert(TimeSpan, float[])` | Insert at time |
| `RemoveRange(int, int)` | Remove range |
| `RemoveRange(TimeSpan, TimeSpan)` | Remove time range |
| `Resample(int, FirFilter?, int)` | Resample |
| `TransformToFrequencyDomain(WindowType?, FftVersion)` | Transform to frequency domain |
| `Dispose()` | Release resources |

---

## SignalSegment struct

`Vorcyc.Mathematics.Experimental.Signals.SignalSegment` is a **readonly struct** implementing `ITimeDomainSignal` and `ISingleThreadTimeDomainSignal` for readonly contiguous sub-segments; features use `Lazy<T>`。

### Properties

#### 1. Signal
- `public Signal Signal { get; }`
  - Gets parent signal.

#### 2. Start
- `public int Start { get; }`
  - Gets segment start index.

#### 3. StartTime
- `public TimeSpan StartTime { get; }`
  - Gets segment start time.

#### 4. Length
- `public int Length { get; }`
  - Gets segment length.

#### 5. Duration
- `public TimeSpan Duration { get; }`
  - Gets segment duration.

#### 6. Samples
- `public Span<float> Samples { get; }`
  - Gets segment sample data.

#### 7. SamplingRate
- `public float SamplingRate { get; }`
  - Gets sample rate.

#### 8. Amplitude / Period / TotalPower / AveragePower / TotalEnergy / AverageEnergy / Rms / ZeroCrossingRate / Entropy
- All `ITimeDomainCharacteristics` properties available with lazy evaluation + SIMD。

### Methods

#### 1. TransformToFrequencyDomain
- `public FrequencyDomain TransformToFrequencyDomain(WindowType? window = null, FftVersion fftVersion = FftVersion.Normal)`
  - Transforms segment to frequency domain.

#### 2. Resample
- `public Signal Resample(int destnationSamplingRate, FirFilter? filter = null, int order = 15)`
  - Resamples and returns a new signal.

#### 3. Decouple
- `public Signal Decouple()`
  - Decouples into standalone signal.

#### 4. Operators
- `+`, `-`, `*`, `/` operators support `SignalSegment` with `float` and `SignalSegment` with `SignalSegment`。

### Code example
```csharp
using System;
using Vorcyc.Mathematics.Experimental.Signals;

public class SignalSegmentExample
{
    public static void Main()
    {
        var signal = new Signal(10000, 44100);
        signal.GenerateWave(WaveShape.Sine, 440, Behaviour.Replace);

        // Get segment (from sample 1000, length 5000)
        var segment = signal[1000, 5000];
        if (segment is SignalSegment seg)
        {
            Console.WriteLine($"Start: {seg.Start}");
            Console.WriteLine($"Length: {seg.Length}");
            Console.WriteLine($"Amplitude: {seg.Amplitude}");
            Console.WriteLine($"TotalPower: {seg.TotalPower}");
            Console.WriteLine($"Rms: {seg.Rms}");
            Console.WriteLine($"ZeroCrossingRate: {seg.ZeroCrossingRate}");

            // Decouple to standalone signal
            var decoupled = seg.Decouple();
            Console.WriteLine($"Decoupled Length: {decoupled.Length}");
            decoupled.Dispose();
        }

        signal.Dispose();
    }
}
```

---

## SignalGeneratingExtension class
`Vorcyc.Mathematics.Experimental.Signals.SignalGeneratingExtension` static extensions to generate waveforms。

### WaveShape enum

| Value | Description |
|----|------|
| `Sine` | Sine wave |
| `Cosine` | Cosine wave |
| `Square` | Square wave |
| `Sawtooth` | Sawtooth wave |
| `Triangle` | Triangle wave |
| `WhiteNoise` | White noise |
| `PinkNoise` | Pink noise |

### Behaviour enum

| Value | Description |
|----|------|
| `Replace` | Replace existing signal |
| `ElementWiseAdd` | Element-wise add to existing signal |
| `ElementWiseSubtract` | Element-wise subtract from existing signal |
| `ElementWiseMultiply` | Element-wise multiply with existing signal |
| `ElementWiseDivide` | Element-wise divide with existing signal |

### Methods

#### 1. GenerateWave
- `public static void GenerateWave(this ISingleThreadTimeDomainSignal signal, WaveShape shape, float frequency, Behaviour behaviour = Behaviour.Replace)`
  - Generates waveform and applies behaviour.
  - Parameters:
    - `signal`: Signal implementing `ISingleThreadTimeDomainSignal`。
    - `shape`: Waveform shape。
    - `frequency`: Waveform frequency。
    - `behaviour`: Processing behaviour; default `Behaviour.Replace`。

### Code example
```csharp
using System;
using Vorcyc.Mathematics.Experimental.Signals;

public class SignalGeneratingExtensionExample
{
    public static void Main()
    {
        var signal = new Signal(1000, 44100);

        // Generate sine wave (replace)
        signal.GenerateWave(WaveShape.Sine, 440, Behaviour.Replace);

        // Add square wave
        signal.GenerateWave(WaveShape.Square, 220, Behaviour.ElementWiseAdd);

        // Add white noise
        signal.GenerateWave(WaveShape.WhiteNoise, 0, Behaviour.ElementWiseAdd);

        Console.WriteLine($"Amplitude: {signal.Amplitude}");
        Console.WriteLine($"Rms: {signal.Rms}");

        signal.Dispose();
    }
}
```

---

> All types below are in the namespace `Vorcyc.Mathematics.Experimental.CurveFitting`

## CurveFitter&lt;T> class
`Vorcyc.Mathematics.Experimental.CurveFitting.CurveFitter<T>` is a generic static unified curve-fitting entry point. `T` is constrained to `unmanaged, IFloatingPointIeee754<T>`。

### Methods

| Method | Description | Model |
|------|------|------|
| `Linear(xData, yData, optimizationMode)` | Linear regression | y = ax + b |
| `Polynomial(xData, yData, degree, optimizationMode)` | Polynomial regression | y = a₀ + a₁x + ... + aₙxⁿ |
| `Exponential(xData, yData, optimizationMode)` | Exponential regression | y = a·e^(bx) |
| `Logarithmic(xData, yData, optimizationMode)` | Logarithmic regression | y = a + b·ln(x) |
| `Power(xData, yData, optimizationMode)` | Power regression | y = a·x^b |
| `Sinusoidal(xData, yData, maxIterations)` | Sinusoidal regression | y = A·sin(Bx + C) + D |
| `CubicSpline(xData, yData)` | Cubic spline interpolation | Piecewise cubic polynomial |
| `LocallyWeighted(xData, yData, bandwidth)` | Locally weighted regression (LOWESS) | Local linear |
| `MovingAverage(xData, yData, windowSize)` | Moving average | Window average |
| `Nonlinear(xData, yData, model, initialParams, ...)` | Nonlinear regression (LM) | Custom f(x, params) |
| `Nonlinear(DataRow[] xData, yData, model, initialParams, ...)` | Multivariate nonlinear regression | Custom f(xVector, params) |
| `GaussianProcess(xData, yData, ...)` | Gaussian process regression (GPR) | Kernel |
| `GaussianProcess(DataRow[] xData, yData, ...)` | Multivariate GPR | Kernel |
| `NeuralNetwork(xData, yData, epochs, hiddenNodes, ...)` | Neural-network regression | MLP |
| `NeuralNetwork(DataRow[] xData, yData, epochs, hiddenNodes, ...)` | Multivariate neural-network regression | MLP |
| `BayesianLinear(DataRow[] xData, yData, alpha, beta)` | Bayesian linear regression | Linear with prior |

> `optimizationMode` defaults to `OptimizationMode.SIMD` (`float`/`double` only). Use `OptimizationMode.Normal` for other types。

### Code example
```csharp
using System;
using Vorcyc.Mathematics.Experimental.CurveFitting;

public class CurveFitterExample
{
    public static void Main()
    {
        float[] xData = { 1, 2, 3, 4, 5 };
        float[] yData = { 2.1f, 4.0f, 5.9f, 8.1f, 10.0f };

        // Linear regression
        var linear = CurveFitter<float>.Linear(xData, yData);
        Console.WriteLine($"Linear MSE: {linear.MeanSquaredError}");
        Console.WriteLine($"Predict(6): {linear.Predict(6)}");

        // Polynomial regression
        var poly = CurveFitter<float>.Polynomial(xData, yData, degree: 2);
        Console.WriteLine($"Polynomial MSE: {poly.MeanSquaredError}");

        // Exponential regression
        float[] yExp = { 1.0f, 2.7f, 7.4f, 20.1f, 54.6f };
        var exp = CurveFitter<float>.Exponential(xData, yExp);
        Console.WriteLine($"Exponential Predict(6): {exp.Predict(6)}");
    }
}
```

---

## CurveFittingMethod enum
`Vorcyc.Mathematics.Experimental.CurveFitting.CurveFittingMethod` enum defines all supported curve-fitting methods。

| Value | Description |
|----|------|
| `LinearRegression` | Linear regression |
| `PolynomialRegression` | Polynomial regression |
| `ExponentialRegression` | Exponential regression |
| `LogarithmicRegression` | Logarithmic regression |
| `PowerRegression` | Power regression |
| `SinusoidalRegression` | Sinusoidal regression |
| `CubicSplineInterpolation` | Cubic spline interpolation |
| `LocallyWeightedRegression` | Locally weighted regression |
| `MovingAverage` | Moving average |
| `NonlinearRegression` | Nonlinear regression |
| `GaussianProcessRegression` | Gaussian process regression |
| `NeuralNetworkRegression` | Neural-network regression |
| `SupportVectorRegression` | Support vector regression |
| `BayesianRegression` | Bayesian regression |

---

## FitResult&lt;T> class
`Vorcyc.Mathematics.Experimental.CurveFitting.FitResult<T>` represents a curve fit result。

### Properties

| Property | Type | Description |
|------|------|------|
| `Predict` | `Func<T, T>` | Fitted prediction function |
| `Parameters` | `T[]` | Fitted parameters (slope, intercept, coefficients, etc.) |
| `MeanSquaredError` | `T` | Mean squared error (MSE) |

> `MultiColumnFitResult<T>` for multivariate input; `MultiPredict` has type `Func<DataRow<T>, T>`。

---

## SignalFitResult&lt;T> class

`CurveFitter<T>.NeuralNetwork(...)` result when inputs are `Signal` instances (DSP-aware MLP regression).

| Property | Type | Description |
|----------|------|-------------|
| `Predict` | `Func<Signal, T>` | Predict scalar target from a signal |
| `Parameters` | `T[]` | Flattened MLP weights |
| `MeanSquaredError` | `T` | Training MSE |

---

## BayesianFitResult&lt;T> class

Returned by `CurveFitter<T>.BayesianLinear(...)`.

| Property | Type | Description |
|----------|------|-------------|
| `PredictMean` | `Func<T[], T>` | Posterior mean prediction |
| `PredictVariance` | `Func<T[], T>` | Predictive variance |
| `MeanParameters` | `T[]` | Posterior mean weights |
| `CovarianceMatrix` | `T[][]` | Posterior covariance |
| `MeanSquaredError` | `T` | Training MSE |

---

## SignalNeuralNetworkOptions class

Options for `CurveFitter<T>.NeuralNetwork(Signal, ...)`.

| Property | Type | Description |
|----------|------|-------------|
| `FeatureMode` | `SignalNeuralNetworkFeatureMode` | How each signal is encoded (default: `Periodogram`) |
| `Stft` | `Stft?` | STFT when `FeatureMode` is `Periodogram` |
| `FeatureExtractor` | `FeatureExtractor?` | Extractor when `FeatureMode` is `FeatureMean` |

---

## SignalNeuralNetworkFeatureMode enum

| Value | Description |
|-------|-------------|
| `Waveform` | Raw samples as N×1×1×L |
| `Periodogram` | Welch-style averaged periodogram (N×1×1×F) |
| `FeatureMean` | Time-averaged frame features from a `FeatureExtractor` |

---

## DataRow&lt;T> struct

`Vorcyc.Mathematics.Experimental.CurveFitting.DataRow<T>` is a readonly struct for one multivariate data row。

### Constructors

- `public DataRow(params T[] columns)`
  - Initializes one data row.

### Properties

- `public T this[int index]` — Gets value at column index。
- `public int ColumnCount` — Gets column count。

---

## OptimizationMode enum
`Vorcyc.Mathematics.Experimental.CurveFitting.OptimizationMode` enum defines fitting optimization modes。

| Value | Description |
|----|------|
| `Normal` | Standard managed code for all `IFloatingPointIeee754<T>` types |
| `SIMD` | SIMD optimization (`float`/`double` only) |

---








