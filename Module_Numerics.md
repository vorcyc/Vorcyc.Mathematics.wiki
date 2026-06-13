Location: [Home](HOME.md) / [Numerics module](Module_Numerics.md)

# Numerics module

This module provides multiple types related to numerical computation, including integers, floating-point numbers, complex numbers, rational numbers, fractions, and more. These types offer high-precision numerical computation and can be converted to and from other numeric types.

> All types below are located in namespace: Vorcyc.Mathematics.Numerics

---

:ledger:Contents  
- :bookmark: [Vorcyc.Mathematics.Numerics.BigFloat struct](#1-vorcycmathematicsnumericsbigfloat-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.Complex&lt;T&gt; struct](#2-vorcycmathematicsnumericscomplext-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.ComplexFp32 struct](#3-vorcycmathematicsnumericscomplexfp32-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.Int24 struct](#4-vorcycmathematicsnumericsint24-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.IntRange struct](#5-vorcycmathematicsnumericsintrange-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.Number class](#6-vorcycmathematicsnumericsnumber-class)
- :bookmark: [Vorcyc.Mathematics.Numerics.Point&lt;T&gt; struct](#7-vorcycmathematicsnumericspointt-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.PointFp32 struct](#8-vorcycmathematicsnumericspointfp32-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.Range&lt;T&gt; class](#9-vorcycmathematicsnumericsranget-class)
- :bookmark: [Vorcyc.Mathematics.Numerics.Rational&lt;T&gt; struct](#10-vorcycmathematicsnumericsrationalt-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.RectangleFP32 struct](#11-vorcycmathematicsnumericsrectanglefp32-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.Size&lt;T&gt; struct](#12-vorcycmathematicsnumericssizet-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.SizeFp32 struct](#13-vorcycmathematicsnumericssizefp32-struct)
- :bookmark: [Vorcyc.Mathematics.Numerics.UInt24 struct](#14-vorcycmathematicsnumericsuint24-struct)

---

## 1. Vorcyc.Mathematics.Numerics.BigFloat struct
A struct representing a high-precision floating-point number.

### Features:
- Represents high-precision floating-point numbers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports conversion to and from other numeric types
- Supports advanced math operations such as square root and exponentiation
- **Fields**: `DataBits`, `Scale`, `Size`, `Exponent`, `IsZero`, `OutOfPrecision`, `GetPrecision`, `GetAccuracy`, `IsPositive`, `IsNegative`, `Sign`, `Int`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`, `Abs`, `Round`, `Floor`, `Ceiling`, `Sqrt`, `Pow`, `Log`, `Exp`, `Parse`, `TryParse`
- **Interface implementations**: `IComparable`, `IComparable<BigFloat>`, `IEquatable<BigFloat>`

### Usage example:
```csharp
BigFloat a = new BigFloat(123.456);
BigFloat b = new BigFloat("789.012");
BigFloat resultAdd = a + b;
BigFloat resultSub = a - b;
BigFloat resultMul = a * b;
BigFloat resultDiv = a / b;
BigFloat resultSqrt = BigFloat.Sqrt(a);
BigFloat resultPow = BigFloat.Pow(a, 2);

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
Console.WriteLine($"Sqrt: {resultSqrt}");
Console.WriteLine($"Pow: {resultPow}");
```



## 2. Vorcyc.Mathematics.Numerics.Complex&lt;T&gt; struct
A struct representing a complex number with a generic numeric type.

### Features:
- Represents complex numbers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports polar coordinate conversion
- Supports magnitude, conjugate, and related operations
- **Fields**: `Real`, `Imaginary`
- **Properties**: `Magnitude`, `Phase`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`, `Negate`, `Conjugate`, `Reciprocal`, `Abs`, `Sqrt`, `Pow`, `Log`, `Exp`, `Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`, `Sinh`, `Cosh`, `Tanh`
- **Operator overloads**: `+`, `-`, `*`, `/`, `==`, `!=`
- **Interface implementations**: `IEquatable<Complex<T>>`, `IFormattable`, `INumberBase<Complex<T>>`, `ISignedNumber<Complex<T>>`

### Usage example:
```csharp
Complex<double> c1 = new Complex<double>(1.0, 2.0);
Complex<double> c2 = new Complex<double>(3.0, 4.0);
Complex<double> resultAdd = c1 + c2;
Complex<double> resultSub = c1 - c2;
Complex<double> resultMul = c1 * c2;
Complex<double> resultDiv = c1 / c2;
double magnitude = Complex<double>.Abs(c1);
Complex<double> conjugate = Complex<double>.Conjugate(c1);

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
Console.WriteLine($"Magnitude: {magnitude}");
Console.WriteLine($"Conjugate: {conjugate}");
```



## 3. Vorcyc.Mathematics.Numerics.ComplexFp32 struct
A struct representing a complex number with single-precision floating-point components.

### Features:
- Represents complex numbers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports polar coordinate conversion
- Supports magnitude, conjugate, and related operations
- **Fields**: `Real`, `Imaginary`
- **Properties**: `Magnitude`, `Phase`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`, `Negate`, `Conjugate`, `Reciprocal`, `Abs`, `Sqrt`, `Pow`, `Log`, `Exp`, `Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`, `Sinh`, `Cosh`, `Tanh`
- **Operator overloads**: `+`, `-`, `*`, `/`, `==`, `!=`
- **Interface implementations**: `IEquatable<ComplexFp32>`, `IFormattable`, `INumberBase<ComplexFp32>`, `ISignedNumber<ComplexFp32>`

### Usage example:
```csharp
ComplexFp32 c1 = new ComplexFp32(1.0f, 2.0f);
ComplexFp32 c2 = new ComplexFp32(3.0f, 4.0f);
ComplexFp32 resultAdd = c1 + c2;
ComplexFp32 resultSub = c1 - c2;
ComplexFp32 resultMul = c1 * c2;
ComplexFp32 resultDiv = c1 / c2;
float magnitude = ComplexFp32.Abs(c1);
ComplexFp32 conjugate = ComplexFp32.Conjugate(c1);

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
Console.WriteLine($"Magnitude: {magnitude}");
Console.WriteLine($"Conjugate: {conjugate}");
```



## 4. Vorcyc.Mathematics.Numerics.Int24 struct
A struct representing a 24-bit signed integer.

### Features:
- Represents 24-bit signed integers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports conversion to and from other numeric types
- **Fields**: `_upper`, `_middle`, `_low`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`
- **Operator overloads**: `+`, `-`, `*`, `/`
- **Interface implementations**: `IMinMaxValue<Int24>`, `IAdditionOperators<Int24, Int24, Int24>`, `ISubtractionOperators<Int24, Int24, Int24>`, `IMultiplyOperators<Int24, Int24, Int24>`, `IDivisionOperators<Int24, Int24, Int24>`, `IAdditiveIdentity<Int24, Int24>`, `IComparable`, `IComparable<Int24>`, `IFormattable`

### Usage example:
```csharp
Int24 a = new Int24(123456);
Int24 b = new Int24(654321);
Int24 resultAdd = a + b;
Int24 resultSub = a - b;
Int24 resultMul = a * b;
Int24 resultDiv = a / b;

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
```


## 5. Vorcyc.Mathematics.Numerics.IntRange struct
A struct representing an integer range.

### Features:
- Represents an integer range
- Checks whether a value is within the range
- Computes the intersection of ranges
- **Fields**: `min`, `max`
- **Properties**: `Min`, `Max`, `Length`
- **Methods**: `IsInside`, `Intersection`, `IsOverlapping`, `ToString`
- **Operator overloads**: `==`, `!=`
- **Interface implementations**: `IEquatable<IntRange>`, `IEnumerable<int>`

### Usage example:
```csharp
IntRange range = new IntRange(1, 10);
bool isInside = range.IsInside(5);
IntRange intersection = range.Intersection(new IntRange(5, 15));

Console.WriteLine($"IsInside: {isInside}");
Console.WriteLine($"Intersection: [{intersection.Min}, {intersection.Max}]");
```



## 6. Vorcyc.Mathematics.Numerics.Number class
A class representing a number as a digit list with arbitrary precision.

### Features:
- Represents arbitrary-precision numbers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports conversion to and from other numeric types
- **Fields**: `digits`, `floatingDigitsCount`, `isNegative`
- **Properties**: `DigitsCount`, `IntegerDigitsCount`, `FloatingDigitsCount`, `FirstDigit`, `LastDigit`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`, `Abs`, `Round`, `Floor`, `Ceiling`, `GetFloatingPart`, `AppendFirstDigit`, `RemoveFirstDigit`, `AppendLastDigit`, `RemoveLastDigit`
- **Interface implementations**: `IComparable<Number>`
### Usage example:
```csharp
Number n1 = new Number("12345678901234567890");
Number n2 = new Number("98765432109876543210");
Number resultAdd = n1 + n2;
Number resultSub = n1 - n2;
Number resultMul = n1 * n2;
Number resultDiv = n1 / n2;

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
```

## 7. Vorcyc.Mathematics.Numerics.Point&lt;T&gt; struct
A struct representing a point on a 2D plane with a generic numeric type.

### Features:
- Represents a point on a 2D plane
- Supports addition and subtraction
- Supports distance calculation
- **Fields**: `_x`, `_y`
- **Properties**: `X`, `Y`, `IsEmpty`
- **Methods**: `Add`, `Subtract`, `ToString`
- **Operator overloads**: `+`, `-`
- **Interface implementations**: `IAdditionOperators<Point<T>, Size<T>, Point<T>>`, `ISubtractionOperators<Point<T>, Size<T>, Point<T>>`, `IEquatable<Point<T>>`

### Usage example:
```csharp
Point<int> p1 = new Point<int>(1, 2);
Point<int> p2 = new Point<int>(3, 4);
Point<int> resultAdd = p1 + p2;
Point<int> resultSub = p1 - p2;
double distance = Point<int>.Distance(p1, p2);

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Distance: {distance}");
```


## 8. Vorcyc.Mathematics.Numerics.PointFp32 struct
A struct representing a point on a 2D plane with single-precision floating-point coordinates.

### Features:
- Represents a point on a 2D plane
- Supports addition and subtraction
- Supports distance calculation
- **Fields**: `x`, `y`
- **Properties**: `X`, `Y`, `IsEmpty`
- **Methods**: `Add`, `Subtract`, `ToString`
- **Operator overloads**: `+`, `-`, `==`, `!=`

### Usage example:
```csharp
PointFp32 p1 = new PointFp32(1.0f, 2.0f);
PointFp32 p2 = new PointFp32(3.0f, 4.0f);
PointFp32 resultAdd = p1 + p2;
PointFp32 resultSub = p1 - p2;
float distance = PointFp32.Distance(p1, p2);

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Distance: {distance}");
```


## 9. Vorcyc.Mathematics.Numerics.Range&lt;T&gt; class
A class representing a value range with a generic numeric type.

### Features:
- Represents a value range
- Checks whether a value is within the range
- Computes intersection and union of ranges
- **Fields**: `_value`
- **Properties**: `Value`, `Minimum`, `Maximum`
- **Methods**: `IsInside`, `Intersection`, `Union`, `IsOverlapping`, `ToString`
- **Interface implementations**: `IEquatable<Range<T>>`

### Usage example:
```csharp
Range<int> range = new Range<int>(1, 10);
bool isInside = range.IsInside(5);
Range<int> intersection = range.Intersection(new Range<int>(5, 15));
Range<int> union = range.Union(new Range<int>(5, 15));

Console.WriteLine($"IsInside: {isInside}");
Console.WriteLine($"Intersection: [{intersection.Minimum}, {intersection.Maximum}]");
Console.WriteLine($"Union: [{union.Minimum}, {union.Maximum}]");
```



## 10. Vorcyc.Mathematics.Numerics.Rational&lt;T&gt; struct
A struct representing a rational number with a generic integer type.

### Features:
- Represents rational numbers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports conversion to and from other numeric types
- **Fields**: `Numerator`, `Denominator`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`, `Negate`, `Reciprocal`, `Abs`, `ToDouble`, `ToFloatingNumber`
- **Interface implementations**: `IComparable<Rational<T>>`, `IEquatable<Rational<T>>`

### Usage example:
```csharp
Rational<int> r1 = new Rational<int>(1, 2);
Rational<int> r2 = new Rational<int>(3, 4);
Rational<int> resultAdd = r1 + r2;
Rational<int> resultSub = r1 - r2;
Rational<int> resultMul = r1 * r2;
Rational<int> resultDiv = r1 / r2;

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
```



## 11. Vorcyc.Mathematics.Numerics.RectangleFP32 struct
A struct representing a rectangle with floating-point coordinates and dimensions.

### Features:
- Represents a rectangle
- Checks whether a point is inside the rectangle
- Computes intersection and union of rectangles
- **Fields**: `x`, `y`, `width`, `height`
- **Properties**: `X`, `Y`, `Width`, `Height`, `Location`, `Size`, `IsEmpty`, `Left`, `Right`, `Top`, `Bottom`
- **Methods**: `Contains`, `Inflate`, `Intersect`, `IntersectsWith`, `Offset`, `ToString`
- **Operator overloads**: `==`, `!=`

### Usage example:
```csharp
RectangleFP32 rect = new RectangleFP32(0.0f, 0.0f, 10.0f, 20.0f);
bool contains = rect.Contains(5.0f, 5.0f);
RectangleFP32 intersection = RectangleFP32.Intersect(rect, new RectangleFP32(5.0f, 5.0f, 10.0f, 20.0f));
RectangleFP32 union = RectangleFP32.Union(rect, new RectangleFP32(5.0f, 5.0f, 10.0f, 20.0f));

Console.WriteLine($"Contains: {contains}");
Console.WriteLine($"Intersection: {intersection}");
Console.WriteLine($"Union: {union}");
```



## 12. Vorcyc.Mathematics.Numerics.Size&lt;T&gt; struct
A struct representing a 2D size with a generic numeric type.
### Features:
- Represents a 2D size
- Supports addition, subtraction, multiplication, division, and related operations
- **Fields**: `_width`, `_height`
- **Properties**: `Width`, `Height`
- **Methods**: `Add`, `Subtract`, `ToString`
- **Operator overloads**: `+`, `-`, `*`, `/`

Usage example:
```csharp
Size<int> size1 = new Size<int>(10, 20);
Size<int> size2 = new Size<int>(5, 5);
Size<int> resultAdd = size1 + size2;
Size<int> resultSub = size1 - size2;
Size<int> resultMul = size1 * 2;
Size<int> resultDiv = size1 / 2;

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
```

## 13. Vorcyc.Mathematics.Numerics.SizeFp32 struct
A struct representing a 2D size with single-precision floating-point dimensions.
### Features:
- Represents a 2D size
- Supports addition, subtraction, multiplication, division, and related operations
- **Fields**: `width`, `height`
- **Properties**: `Width`, `Height`, `IsEmpty`
- **Methods**: `Add`, `Subtract`, `ToString`
- **Operator overloads**: `+`, `-`, `==`, `!=`
- 
Usage example:
```csharp
SizeFp32 size1 = new SizeFp32(10.0f, 20.0f);
SizeFp32 size2 = new SizeFp32(5.0f, 5.0f);
SizeFp32 resultAdd = size1 + size2;
SizeFp32 resultSub = size1 - size2;
SizeFp32 resultMul = size1 * 2.0f;
SizeFp32 resultDiv = size1 / 2.0f;

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
```




## 14. Vorcyc.Mathematics.Numerics.UInt24 struct
A struct representing a 24-bit unsigned integer.
## Features:
- Represents 24-bit unsigned integers
- Supports addition, subtraction, multiplication, division, and related operations
- Supports conversion to and from other numeric types
- **Fields**: `_upper`, `_middle`, `_low`
- **Methods**: `Add`, `Subtract`, `Multiply`, `Divide`
- **Operator overloads**: `+`, `-`, `*`, `/`
- **Interface implementations**: `IMinMaxValue<UInt24>`, `IAdditionOperators<UInt24, UInt24, UInt24>`, `ISubtractionOperators<UInt24, UInt24, UInt24>`, `IMultiplyOperators<UInt24, UInt24, UInt24>`, `IDivisionOperators<UInt24, UInt24, UInt24>`, `IAdditiveIdentity<UInt24, UInt24>`

Usage example:
```csharp
UInt24 a = new UInt24(123456);
UInt24 b = new UInt24(654321);
UInt24 resultAdd = a + b;
UInt24 resultSub = a - b;
UInt24 resultMul = a * b;
UInt24 resultDiv = a / b;

Console.WriteLine($"Add: {resultAdd}");
Console.WriteLine($"Subtract: {resultSub}");
Console.WriteLine($"Multiply: {resultMul}");
Console.WriteLine($"Divide: {resultDiv}");
```
