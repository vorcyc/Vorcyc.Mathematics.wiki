    当前位置 : [首页](HOME_zh.md)/[机器学习模块](Module_MachineLearning_zh.md)

# 机器学习模块 - Machine Learning Module

`Vorcyc.Mathematics.MachineLearning` 命名空间包含多种机器学习算法和工具类，包括数值决策树/随机森林、K 最近邻（`KnnClassifier` / `KNN`）、多元线性回归、多项式回归、岭回归、简单线性回归、支持向量机、高斯朴素贝叶斯、DBSCAN 聚类、期望最大化、高斯混合模型、层次聚类、K 均值聚类、矢量量化、因子分析、主成分分析 (PCA)、t-SNE 降维算法等。此外，还包括多种距离度量类。**0.9** 起模块提供统一接口、流水线、数值特征分类器、集成学习与评估工具（见下表）；可运行示例见 `Examples/MachineLearning_example/`。

| 子系统 | 命名空间 / 类型 | 说明 |
|--------|-----------------|------|
| 接口 | `IClassifier<T>`、`IRegressor<T>`、`IPreprocessor<T>` | 分类、回归、预处理统一契约 |
| 流水线 | `ClassificationPipeline<T>`、`RegressionPipeline<T>` | 预处理器链 + 模型 |
| 分类 | `Classfication.*`、`KnnClassifier`、`NumericDecisionTree`、`NumericRandomForest` | Softmax、KNN、逻辑回归、OvR、GNB、数值树/森林 |
| 集成 | `AdaBoostClassifier<T>`、`GradientBoostingClassifier<T>` | SAMME 决策桩、梯度提升多分类 |
| 回归 | `Regression.*`、`KnnRegressor` | 多元线性/岭回归、KNN 回归；MLR/MVR/KnnRegressor 实现 `IBatchRegressor` |
| 预处理 | `Preprocessing.*` | `StandardScaler`、`MinMaxScaler`、`LabelEncoder`、`OneHotEncoder` |
| 评估 | `EvaluationMetrics`、`ClassificationMetrics` | MSE/RMSE/准确率、混淆矩阵、P/R/F1 |
| 工具 | `DataSplit`、`CrossValidation`、`GridSearch`、`ModelBatchExtensions`、`IBatchClassifier` / `IBatchRegressor` | 划分、K 折 CV、网格搜索、批量预测 |
| 降维 | `DimensionalityReduction.LDA` | 线性判别分析 |
| 序列化 | `Serialization.ModelJsonPersistence` | Scaler / Softmax JSON 持久化 |

### 快速示例

**分类流水线**

```csharp
var pipeline = new ClassificationPipeline<double>()
    .AddPreprocessor(new StandardScaler<double>())
    .SetClassifier(new SoftmaxRegression<double>(learningRate: 0.1, epochs: 2000));
pipeline.Fit(xTrain, yTrain);
int label = pipeline.Predict(sample);
```

**回归流水线 + K 折交叉验证**

```csharp
IRegressor<double> model = new MultipleLinearRegression<double>();
var regPipe = new RegressionPipeline<double>()
    .AddPreprocessor(new StandardScaler<double>())
    .SetRegressor(model);
regPipe.Fit(x, y);
double[] yHat = regPipe.PredictBatch(x);

var cv = CrossValidation.ValidateRegressor(
    x, y, folds: 5, seed: 1,
    buildPredictor: (xTr, yTr) =>
    {
        var m = new MultivariateRidgeRegression<double>(0.01);
        m.Fit(xTr, yTr);
        return s => m.Predict(s);
    });
```

**AdaBoost / 梯度提升**

```csharp
var ada = new AdaBoostClassifier<double>(nEstimators: 50);
ada.Fit(xTrain, yTrain);

var gbt = new GradientBoostingClassifier<double>(nEstimators: 50, learningRate: 0.1, maxDepth: 3);
gbt.Fit(xTrain, yTrain);
```

### 0.9 分类器完整示例

以下示例使用二维数值特征与整数类别标签（`0`、`1`、`2`），与 `Examples/MachineLearning_example` 及 `TESTS/ML_module_test` 中的用法一致。所有分类器均实现 `IClassifier<T>`，统一调用 `Fit(x, y)` / `Predict(sample)`。

```powershell
# 运行完整分类演示（默认）
dotnet run --project Examples/MachineLearning_example

# 回归流水线演示
dotnet run --project Examples/MachineLearning_example -- regression
```

**数据划分**

```csharp
using Vorcyc.Mathematics.MachineLearning;

// x: [样本数, 特征数]，y: 整数类别
double[,] x = { /* ... */ };
int[] y = { /* ... */ };

var (xTrain, yTrain, xTest, yTest) = DataSplit.TrainTestSplit(x, y, testRatio: 0.25, seed: 7);
```

**数值决策树 / 随机森林**

```csharp
var tree = new NumericDecisionTree<double>(maxDepth: 8);
tree.Fit(xTrain, yTrain);
int label = tree.Predict([2.1, 1.8]);

var forest = new NumericRandomForest<double>(
    numTrees: 80, maxFeatures: 2, maxDepth: 10, seed: 11);
forest.Fit(xTrain, yTrain);
label = forest.Predict([2.1, 1.8]);
```

**高斯朴素贝叶斯 / KNN**

```csharp
using Vorcyc.Mathematics.MachineLearning.Classfication;

var gnb = new GaussianNaiveBayes<double>();
gnb.Fit(xTrain, yTrain);
label = gnb.Predict([2.1, 1.8]);

// 各类别后验概率（字典：类别 → 概率）
var posteriors = gnb.PredictProbabilities([2.1, 1.8]);

var knn = new KnnClassifier<double>(k: 3);
knn.Fit(xTrain, yTrain);
label = knn.Predict([2.1, 1.8]);

var knnReg = new KnnRegressor<double>(k: 3);
knnReg.Fit(xTrainReg, yTrainReg);
double yHat = knnReg.Predict(sample);
double[] yBatch = knnReg.PredictBatch(xTestReg);
```

**Softmax / 逻辑回归 / One-vs-Rest**

```csharp
var softmax = new SoftmaxRegression<double>(learningRate: 0.1, epochs: 2500);
softmax.Fit(xTrain, yTrain);
label = softmax.Predict([2.1, 1.8]);

// 二分类（标签须为 0 或 1）
var logit = new LogisticRegression<double>(learningRate: 0.05, epochs: 2000);
logit.Fit(xTrainBinary, yTrainBinary);

// 多分类：内部为每个类别训练一个二分类器
var ovr = new OneVsRestClassifier<double>(learningRate: 0.1, epochs: 2500);
ovr.Fit(xTrain, yTrain);
label = ovr.Predict([2.1, 1.8]);
```

**评估指标**

```csharp
// 批量预测（实现 IBatchClassifier 的模型走优化路径：树/森林、GNB、KNN、Softmax、Logistic、OvR、流水线等）
int[] predictions = forest.PredictBatch(xTest);
// 或：var predictions = ModelBatchExtensions.PredictBatch(anyClassifier, xTest);

double accuracy = EvaluationMetrics.Accuracy(yTest, predictions);

var cm = ClassificationMetrics.ConfusionMatrix(yTest, predictions);
double macroF1 = ClassificationMetrics.MacroF1(cm);
double microF1 = ClassificationMetrics.MicroF1(cm);
double precision0 = ClassificationMetrics.Precision(cm, classLabel: 0);

```

**Softmax / Logistic mini-batch 训练**

```csharp
var softmax = new SoftmaxRegression<double>(
    learningRate: 0.1, epochs: 2000, batchSize: 32, seed: 42);
softmax.Fit(xTrain, yTrain);

var logit = new LogisticRegression<double>(
    learningRate: 0.05, epochs: 2000, batchSize: 32, seed: 42);
logit.Fit(xTrainBinary, yTrainBinary);
```

**K 折交叉验证**

```csharp
var cv = CrossValidation.Validate(
    x, y,
    folds: 5,
    seed: 21,
    buildPredictor: (xTr, yTr) =>
    {
        var model = new GaussianNaiveBayes<double>();
        model.Fit(xTr, yTr);
        return sample => model.Predict(sample);
    });

Console.WriteLine($"准确率: {cv.MeanAccuracy:P1} ± {cv.StdAccuracy:P1}");
Console.WriteLine($"Macro-F1: {cv.MeanMacroF1:F3} ± {cv.StdMacroF1:F3}");
```

**网格搜索（超参数）**

```csharp
var candidates = new[]
{
    new { Epochs = 1000, Lr = 0.05 },
    new { Epochs = 2000, Lr = 0.10 }
};

var result = GridSearch.SearchClassifier(
    x, y,
    candidates,
    opt => new SoftmaxRegression<double>(learningRate: opt.Lr, epochs: opt.Epochs),
    folds: 3,
    seed: 5);

// 用最佳超参在全量数据上重训
var bestOpts = result.BestOptions;
var bestModel = new SoftmaxRegression<double>(learningRate: bestOpts.Lr, epochs: bestOpts.Epochs);
bestModel.Fit(x, y);
label = bestModel.Predict([2.1, 1.8]);
```

**JSON 持久化（Scaler + Softmax）**

```csharp
using Vorcyc.Mathematics.MachineLearning.Preprocessing;
using Vorcyc.Mathematics.MachineLearning.Serialization;

var scaler = new StandardScaler<double>();
scaler.Fit(xTrain);
ModelJsonPersistence.SaveStandardScaler(scaler, "scaler.json");

var xScaled = scaler.Transform(xTrain);
var model = new SoftmaxRegression<double>(learningRate: 0.1, epochs: 2000);
model.Fit(xScaled, yTrain);
ModelJsonPersistence.SaveSoftmaxRegression(model, "softmax.json");

// 加载后推理
var loadedScaler = ModelJsonPersistence.LoadStandardScaler("scaler.json");
var loadedModel = ModelJsonPersistence.LoadSoftmaxRegression("softmax.json");
label = loadedModel.Predict(loadedScaler.Transform([2.1, 1.8]));
```

**线性判别分析（LDA）**

```csharp
using Vorcyc.Mathematics.MachineLearning.DimensionalityReduction;

var lda = new LinearDiscriminantAnalysis<double>(components: 1);
lda.Fit(x, y);
label = lda.Predict([2.1, 1.8]);
var projected = lda.Transform([2.1, 1.8]); // 降维后的特征
```

---

> 以下所有类型都位于命名空间 : Vorcyc.Mathematics.MachineLearning

:ledger:目录  
- :bookmark: [模块概览与新增 API](#模块概览与新增-api)（见上文表格）
- :bookmark: [0.9 分类器完整示例](#09-分类器完整示例)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.KNN&lt;T> 类](#vorcycmathematicsmachinelearningknnt-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.MultipleLinearRegression&lt;T> 类](#vorcycmathematicsmachinelearningmultiplelinearregressiont-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.SimpleLinearRegression&lt;T> 类](#vorcycmathematicsmachinelearningsimplelinearregressiont-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Regression.PolynomialRegression&lt;T> 类](#vorcycmathematicsmachinelearningregressionpolynomialregressiont-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Regression.RidgeRegression&lt;T> 类](#vorcycmathematicsmachinelearningregressionridgeregressiont-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.SupportVectorMachine&lt;TSelf> 类](#vorcycmathematicsmachinelearningsupportvectormachinetself-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Clustering.DBSCAN&lt;T> 类](#vorcycmathematicsmachinelearningclusteringdbscant-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Clustering.ExpectationMaximization&lt;T> 类](#vorcycmathematicsmachinelearningclusteringexpectationmaximizationt-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Clustering.GMM&lt;T> 类](#vorcycmathematicsmachinelearningclusteringgmmt-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Clustering.HierarchicalClustering&lt;T> 类](#vorcycmathematicsmachinelearningclusteringhierarchicalclusteringt-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Clustering.KMeansClusterer&lt;T> 类](#vorcycmathematicsmachinelearningclusteringkmeansclusterert-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.Clustering.VectorQuantization&lt;T> 类](#vorcycmathematicsmachinelearningclusteringvectorquantizationt-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.FactorAnalysis&lt;T> 类](#vorcycmathematicsmachinelearningdimensionalityreductionfactoranalysist-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.PCA&lt;TSelf> 类](#vorcycmathematicsmachinelearningdimensionalityreductionpcatself-类)
- :bookmark: [Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.TSNE&lt;T> 类](#vorcycmathematicsmachinelearningdimensionalityreductiontsnet-类)
- :bookmark: [距离度量类](#距离度量类)


---



## Vorcyc.Mathematics.MachineLearning.KNN&lt;T> 类

`KNN<T>` 用于增量式 K 近邻**回归**（`Add` / `Regress` / `RegressBatch`）；矩阵训练请使用 `KnnRegressor<T>`（`IRegressor` + `IBatchRegressor`）。分类请使用 `KnnClassifier<T>`。

### 属性

#### 1. Task
- `public MachineLearningTask Task { get; }`
  - 固定为 `MachineLearningTask.Regression`。

### 构造器

#### 1. KNN
- `public KNN()`
  - 初始化 KNN 类的新实例。

### 方法

#### 1. Add
- `public void Add(Point<T> point, T target)` / `Add(ReadOnlySpan<T> features, T target)`
  - 添加回归样本。

#### 2. Regress
- `public T Regress(Point<T> point, int k)` / `Regress(ReadOnlySpan<T> features, int k, bool distanceWeighted = false)`
  - 对特征向量进行 K 近邻回归；可选距离加权平均。

### 代码示例

```csharp
using Vorcyc.Mathematics.MachineLearning;
using Vorcyc.Mathematics.Numerics;

var knn = new KNN<double>();
knn.Add(new Point<double>(1.0, 0.0), 2.0);
knn.Add(new Point<double>(2.0, 0.0), 4.0);
knn.Add(new Point<double>(3.0, 0.0), 6.0);
double y = knn.Regress(new Point<double>(2.5, 0.0), k: 2);

// 分类
var clf = new KnnClassifier<double>(k: 3);
clf.Fit(xTrain, yTrain);
int label = clf.Predict(sample);
```


## Vorcyc.Mathematics.MachineLearning.MultipleLinearRegression&lt;T> 类

Vorcyc.Mathematics.MachineLearning.MultipleLinearRegression&lt;T> 是一个用于对数据集进行多元线性回归的类。正规方程在正定情形下优先使用 Cholesky 分解求解（`LinearEquationSolver.CholeskySolve`），否则回退 LU。

### 属性

#### 1. Coefficients
- `public T[]? Coefficients { get; }`
  - 获取回归模型的回归系数。

#### 2. Intercept
- `public T? Intercept { get; }`
  - 获取回归模型的截距。

#### 3. Task
- `public MachineLearningTask Task { get; }`
  - 获取多元线性回归的任务类型，支持回归。

### 方法

#### 1. Learn
- `public void Learn(T[,] x, T[] y)`
  - 学习多元线性回归模型的回归系数和截距。
  - 参数:
    - `x`: 自变量矩阵。
    - `y`: 因变量向量。

#### 2. Predict
- `public T? Predict(T[] x)`
  - 根据给定的自变量和回归系数预测因变量的值。
  - 参数:
    - `x`: 自变量。
  - 返回值: 预测的因变量值。

### 代码示例
以下是一个使用 MultipleLinearRegression&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning;

public class MultipleLinearRegressionExample
{
    public static void Main()
    {
        // 定义自变量矩阵
        double[,] x = new double[,] { { 1, 2 }, { 2, 3 }, { 3, 4 }, { 4, 5 }, { 5, 6 } };
        // 定义因变量向量
        double[] y = new double[] { 2, 3, 5, 7, 11 };

        // 创建多元线性回归实例
        var regression = new MultipleLinearRegression<double>();
        regression.Learn(x, y);

        // 输出回归模型的截距和回归系数
        Console.WriteLine("Intercept: " + regression.Intercept);
        Console.WriteLine("Coefficients:");
        for (int i = 0; i < regression.Coefficients.Length; i++)
        {
            Console.WriteLine("Coefficient " + (i + 1) + ": " + regression.Coefficients[i]);
        }

        // 预测新输入的因变量值
        double[] newInput = new double[] { 6, 7 };
        double prediction = regression.Predict(newInput).Value;
        Console.WriteLine("Predicted value for input " + string.Join(", ", newInput) + ": " + prediction);
    }
}
```



## Vorcyc.Mathematics.MachineLearning.SimpleLinearRegression&lt;T> 类

Vorcyc.Mathematics.MachineLearning.SimpleLinearRegression&lt;T> 是一个用于一元线性回归的类。

### 属性

#### 1. Slope
- `public T? Slope { get; }`
  - 获取线性回归模型的斜率。

#### 2. Intercept
- `public T? Intercept { get; }`
  - 获取线性回归模型的截距。

#### 3. Task
- `public MachineLearningTask Task { get; }`
  - 获取一元线性回归的任务类型，支持回归。

### 方法

#### 1. Learn
- `public (T slope, T intercept) Learn(Point<T>[] data)`
  - 计算线性回归模型的斜率和截距。
  - 参数:
    - `data`: 包含数据点的数组。
  - 返回值: 返回一个元组，包含斜率和截距。

- `public (T slope, T intercept) Learn(Span<T> x, Span<T> y)`
  - 计算线性回归模型的斜率和截距。
  - 参数:
    - `x`: 自变量的数组。
    - `y`: 因变量的数组。
  - 返回值: 返回一个元组，包含斜率和截距。

#### 2. GetX
- `public T GetX(T y)`
  - 根据给定的 y 值、斜率和截距计算 x 值。
  - 参数:
    - `y`: 因变量的值。
  - 返回值: 返回计算得到的 x 值。

#### 3. GetY
- `public T GetY(T x)`
  - 根据给定的 x 值、斜率和截距计算 y 值。
  - 参数:
    - `x`: 自变量的值。
  - 返回值: 返回计算得到的 y 值。

### 代码示例
以下是一个使用 SimpleLinearRegression&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning;
using static System.Runtime.InteropServices.JavaScript.JSType;
public class SimpleLinearRegressionExample
{
    public static void Main()
    {
        // 定义数据点
        var data = new Point<double>[] { new Point<double>(1.0, 2.0), new Point<double>(2.0, 3.0), new Point<double>(3.0, 5.0), new Point<double>(4.0, 4.0), new Point<double>(5.0, 6.0) };
        // 创建一元线性回归实例
        var regression = new SimpleLinearRegression<double>();
        var (slope, intercept) = regression.Learn(data);

        // 输出回归模型的斜率和截距
        Console.WriteLine($"Slope: {slope}, Intercept: {intercept}");

        // 预测新输入的 y 值
        var x = 6.0;
        var y = regression.GetY(x);
        Console.WriteLine($"For x = {x}, predicted y = {y}");
    }
}
```

## Vorcyc.Mathematics.MachineLearning.SupportVectorMachine&lt;TSelf> 类

Vorcyc.Mathematics.MachineLearning.SupportVectorMachine&lt;TSelf> 是一个简单的线性支持向量机（SVM）实现，支持选择核函数。

### 属性

#### 1. Task
- `public MachineLearningTask Task { get; }`
  - 获取支持向量机的任务类型，支持分类和回归。

### 构造器

#### 1. SupportVectorMachine
- `public SupportVectorMachine(int featureCount, TSelf? learningRate = null, int epochs = 1000, SupportVectorMachineKernelType kernelType = SupportVectorMachineKernelType.Linear)`
  - 初始化 SupportVectorMachine 类的新实例。
  - 参数:
    - `featureCount`: 输入数据的特征数量。
    - `learningRate`: 训练算法的学习率。为 null 时默认为 0.01。
    - `epochs`: 训练的轮数。
    - `kernelType`: 核函数类型。默认为线性核函数。

### 方法

#### 1. Train
- `public void Train(TSelf[][] inputs, int[] outputs)`
  - 使用提供的训练数据训练 SVM。
  - 参数:
    - `inputs`: 输入数据，每个元素是一个特征值数组。
    - `outputs`: 与输入数据对应的输出标签。

#### 2. Predict
- `public int Predict(Span<TSelf> input)`
  - 预测给定输入数据的类别标签。
  - 参数:
    - `input`: 输入数据，一个特征值数组。
  - 返回值: 预测的类别标签（1 或 -1）。

#### 3. PredictRaw
- `private TSelf PredictRaw(TSelf[] input)`
  - 计算给定输入数据的原始预测值。
  - 参数:
    - `input`: 输入数据，一个特征值数组。
  - 返回值: 原始预测值。

#### 4. GetKernelFunction
- `private Func<TSelf[], TSelf[], TSelf> GetKernelFunction(SupportVectorMachineKernelType kernelType)`
  - 获取指定类型的核函数。
  - 参数:
    - `kernelType`: 核函数类型。
  - 返回值: 核函数的委托。

#### 5. LinearKernel
- `private static TSelf LinearKernel(TSelf[] x, TSelf[] y)`
  - 线性核函数。
  - 参数:
    - `x`: 第一个输入向量。
    - `y`: 第二个输入向量。
  - 返回值: 核函数的计算结果。

#### 6. PolynomialKernel
- `private static TSelf PolynomialKernel(TSelf[] x, TSelf[] y)`
  - 多项式核函数。
  - 参数:
    - `x`: 第一个输入向量。
    - `y`: 第二个输入向量。
  - 返回值: 核函数的计算结果。

#### 7. GaussianKernel
- `private static TSelf GaussianKernel(TSelf[] x, TSelf[] y)`
  - 高斯核函数（RBF）。
  - 参数:
    - `x`: 第一个输入向量。
    - `y`: 第二个输入向量。
  - 返回值: 核函数的计算结果。

#### 8. SigmoidKernel
- `private static TSelf SigmoidKernel(TSelf[] x, TSelf[] y)`
  - Sigmoid 核函数。
  - 参数:
    - `x`: 第一个输入向量。
    - `y`: 第二个输入向量。
  - 返回值: 核函数的计算结果。

### 代码示例
以下是一个使用 SupportVectorMachine&lt;TSelf> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning;
public class SupportVectorMachineExample
{
    public static void Main()
    {
        // 定义训练数据
        double[][] inputs = new double[][] { new double[] { 1.0, 2.0 }, new double[] { 2.0, 3.0 }, new double[] { 3.0, 3.0 }, new double[] { 6.0, 5.0 }, new double[] { 7.0, 8.0 } };
        int[] outputs = new int[] { 1, 1, -1, -1, 1 };
        // 创建支持向量机实例
        var svm = new SupportVectorMachine<double>(2);

        // 训练支持向量机
        svm.Train(inputs, outputs);

        // 预测新输入的类别标签
        double[] newInput = new double[] { 4.0, 4.0 };
        int prediction = svm.Predict(newInput);
        Console.WriteLine($"Prediction for input {string.Join(", ", newInput)}: {prediction}");
    }
}
```




## Vorcyc.Mathematics.MachineLearning.Clustering.DBSCAN&lt;T> 类

Vorcyc.Mathematics.MachineLearning.Clustering.DBSCAN&lt;T> 是一个用于二维平面点的 DBSCAN 聚类算法类。

### 属性

#### 1. Task
- `public MachineLearningTask Task { get; }`
  - 获取 DBSCAN 的任务类型，支持聚类。

### 构造器

#### 1. DBSCAN
- `public DBSCAN(Point<T>[] points, T eps, int minPts)`
  - 使用指定的点、邻域半径和最小点数初始化 DBSCAN 类的新实例。
  - 参数:
    - `points`: 要聚类的点。
    - `eps`: 邻域半径。
    - `minPts`: 形成一个聚类的最小点数。

### 方法

#### 1. Cluster
- `public List<List<Point<T>>> Cluster()`
  - 执行 DBSCAN 聚类。
  - 返回值: 聚类的列表，每个聚类是一个点的列表。

#### 2. ExpandCluster
- `private void ExpandCluster(Point<T> point, List<Point<T>> neighbors, List<Point<T>> cluster)`
  - 扩展聚类。
  - 参数:
    - `point`: 当前点。
    - `neighbors`: 当前点的邻居。
    - `cluster`: 当前聚类。

#### 3. GetNeighbors
- `private List<Point<T>> GetNeighbors(Point<T> point)`
  - 获取点的邻居。
  - 参数:
    - `point`: 当前点。
  - 返回值: 邻居的列表。

### 代码示例
以下是一个使用 DBSCAN&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using System.Collections.Generic;
using Vorcyc.Mathematics.MachineLearning.Clustering;
public class DBSCANExample
{
    public static void Main()
    { 
        
        // 定义点
        var points = new Point<double>[] { new Point<double>(1.0, 2.0), new Point<double>(2.0, 2.0), new Point<double>(2.0, 3.0), new Point<double>(8.0, 7.0), new Point<double>(8.0, 8.0), new Point<double>(25.0, 80.0) };
        // 创建 DBSCAN 实例
        var dbscan = new DBSCAN<double>(points, 3.0, 2);

        // 执行聚类
        var clusters = dbscan.Cluster();

        // 输出聚类结果
        for (int i = 0; i < clusters.Count; i++)
        {
            Console.WriteLine($"Cluster {i + 1}:");
            foreach (var point in clusters[i])
            {
                Console.WriteLine($"({point.X}, {point.Y})");
            }
        }
    }
}
```


## Vorcyc.Mathematics.MachineLearning.Clustering.ExpectationMaximization&lt;T> 类

Vorcyc.Mathematics.MachineLearning.Clustering.ExpectationMaximization&lt;T> 是一个用于实现期望最大化（EM）算法的类。

### 属性

#### 1. Means
- `public IReadOnlyList<Vector<T>> Means { get; }`
  - 获取聚类中心（均值）。

#### 2. Covariances
- `public IReadOnlyList<Matrix<T>> Covariances { get; }`
  - 获取协方差矩阵。

#### 3. Weights
- `public IReadOnlyList<T> Weights { get; }`
  - 获取权重。

#### 4. Task
- `public MachineLearningTask Task { get; }`
  - 获取期望最大化算法的任务类型，支持聚类。

### 构造器

#### 1. ExpectationMaximization
- `public ExpectationMaximization(int numClusters)`
  - 初始化 ExpectationMaximization 类的新实例。
  - 参数:
    - `numClusters`: 聚类的数量。

### 方法

#### 1. Fit
- `public void Fit(List<Vector<T>> data)`
  - 使用期望最大化算法拟合数据。
  - 参数:
    - `data`: 要拟合的数据，表示为向量的列表。

### 代码示例
以下是一个使用 ExpectationMaximization&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using System.Collections.Generic;
using Vorcyc.Mathematics.MachineLearning.Clustering;
public class ExpectationMaximizationExample
{
    public static void Main()
    { 
        // 定义数据点
        var data = new List<Vector<double>>
        { 
            new Vector<double>(new double[] { 1.0, 2.0 }), 
            new Vector<double>(new double[] { 2.0, 2.0 }), 
            new Vector<double>(new double[] { 2.0, 3.0 }),
            new Vector<double>(new double[] { 8.0, 7.0 }), 
            new Vector<double>(new double[] { 8.0, 8.0 }),
            new Vector<double>(new double[] { 25.0, 80.0 }) 
        };
        // 创建期望最大化实例
        var em = new ExpectationMaximization<double>(2);

        // 拟合数据
        em.Fit(data);

        // 输出聚类中心
        Console.WriteLine("Cluster Centers (Means):");
        foreach (var mean in em.Means)
        {
            Console.WriteLine($"({string.Join(", ", mean.Elements)})");
        }

        // 输出协方差矩阵
        Console.WriteLine("Covariance Matrices:");
        foreach (var covariance in em.Covariances)
        {
            for (int i = 0; i < covariance.Rows; i++)
            {
                for (int j = 0; j < covariance.Columns; j++)
                {
                    Console.Write($"{covariance[i, j]} ");
                }
                Console.WriteLine();
            }
            Console.WriteLine();
        }

        // 输出权重
        Console.WriteLine("Weights:");
        foreach (var weight in em.Weights)
        {
            Console.WriteLine(weight);
        }
    }
}
```

## Vorcyc.Mathematics.MachineLearning.Clustering.GMM&lt;T> 类

Vorcyc.Mathematics.MachineLearning.Clustering.GMM&lt;T> 是一个用于实现高斯混合模型（GMM）的类。

### 属性

#### 1. Means
- `public IReadOnlyList<Vector<T>> Means { get; }`
  - 获取聚类中心（均值）。

#### 2. Covariances
- `public IReadOnlyList<Matrix<T>> Covariances { get; }`
  - 获取协方差矩阵。

#### 3. Weights
- `public IReadOnlyList<T> Weights { get; }`
  - 获取权重。

#### 4. Task
- `public MachineLearningTask Task { get; }`
  - 获取高斯混合模型的任务类型，支持聚类。

### 构造器

#### 1. GMM
- `public GMM(int numComponents, int maxIterations = 100, double tolerance = 1e-6)`
  - 初始化 GMM 类的新实例。
  - 参数:
    - `numComponents`: 高斯分布的数量。
    - `maxIterations`: 最大迭代次数。
    - `tolerance`: 对数似然函数的收敛容差。

### 方法

#### 1. Fit
- `public void Fit(List<Vector<T>> data)`
  - 使用高斯混合模型拟合数据。
  - 参数:
    - `data`: 要拟合的数据，表示为向量的列表。

### 代码示例
以下是一个使用 GMM&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using System.Collections.Generic;
using Vorcyc.Mathematics.MachineLearning.Clustering;
public class GMMExample
{
    public static void Main()
    {
        // 定义数据点
        var data = new List<Vector<double>>
        {
            new Vector<double>(new double[] { 1.0, 2.0 }),
            new Vector<double>(new double[] { 2.0, 2.0 }),
            new Vector<double>(new double[] { 2.0, 3.0 }),
            new Vector<double>(new double[] { 8.0, 7.0 }),
            new Vector<double>(new double[] { 8.0, 8.0 }),
            new Vector<double>(new double[] { 25.0, 80.0 })
        };
        // 创建高斯混合模型实例
        var gmm = new GMM<double>(2);

        // 拟合数据
        gmm.Fit(data);

        // 输出聚类中心
        Console.WriteLine("Cluster Centers (Means):");
        foreach (var mean in gmm.Means)
        {
            Console.WriteLine($"({string.Join(", ", mean.Elements)})");
        }

        // 输出协方差矩阵
        Console.WriteLine("Covariance Matrices:");
        foreach (var covariance in gmm.Covariances)
        {
            for (int i = 0; i < covariance.Rows; i++)
            {
                for (int j = 0; j < covariance.Columns; j++)
                {
                    Console.Write($"{covariance[i, j]} ");
                }
                Console.WriteLine();
            }
            Console.WriteLine();
        }

        // 输出权重
        Console.WriteLine("Weights:");
        foreach (var weight in gmm.Weights)
        {
            Console.WriteLine(weight);
        }
    }
}
```


## Vorcyc.Mathematics.MachineLearning.Clustering.HierarchicalClustering&lt;T> 类

Vorcyc.Mathematics.MachineLearning.Clustering.HierarchicalClustering&lt;T> 是一个用于二维平面点的层次聚类算法类。

### 属性

#### 1. Task
- `public MachineLearningTask Task { get; }`
  - 获取层次聚类的任务类型，支持聚类。

### 构造器

#### 1. HierarchicalClustering
- `public HierarchicalClustering(Point<T>[] points)`
  - 使用指定的点初始化 HierarchicalClustering 类的新实例。
  - 参数:
    - `points`: 要聚类的点。

### 方法

#### 1. Cluster
- `public List<List<Point<T>>> Cluster(int k)`
  - 对点执行层次聚类，直到达到指定数量的聚类。
  - 参数:
    - `k`: 所需的聚类数量。
  - 返回值: 聚类的列表，每个聚类是一个点的列表。

#### 2. FindClosestClusters
- `private (int cluster1, int cluster2, T minDistance) FindClosestClusters()`
  - 查找最接近的两个聚类。
  - 返回值: 最接近的两个聚类的索引和它们之间的距离。

#### 3. AverageLinkage
- `private T AverageLinkage(List<Point<T>> cluster1, List<Point<T>> cluster2)`
  - 计算两个聚类之间的平均连接距离。
  - 参数:
    - `cluster1`: 第一个聚类。
    - `cluster2`: 第二个聚类。
  - 返回值: 两个聚类之间的平均连接距离。

#### 4. Distance
- `private T Distance(Point<T> a, Point<T> b)`
  - 计算两个点之间的欧几里得距离。
  - 参数:
    - `a`: 第一个点。
    - `b`: 第二个点。
  - 返回值: 两个点之间的欧几里得距离。

### 代码示例
以下是一个使用 HierarchicalClustering&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using System.Collections.Generic;
using Vorcyc.Mathematics.MachineLearning.Clustering;
public class HierarchicalClusteringExample
{
    public static void Main()
    {
        // 定义点
        var points = new Point<double>[]
        {
            new Point<double>(1.0, 2.0),
            new Point<double>(2.0, 2.0),
            new Point<double>(2.0, 3.0),
            new Point<double>(8.0, 7.0),
            new Point<double>(8.0, 8.0),
            new Point<double>(25.0, 80.0)
        };
        // 创建层次聚类实例
        var hierarchicalClustering = new HierarchicalClustering<double>(points);

        // 执行聚类
        var clusters = hierarchicalClustering.Cluster(2);

        // 输出聚类结果
        for (int i = 0; i < clusters.Count; i++)
        {
            Console.WriteLine($"Cluster {i + 1}:");
            foreach (var point in clusters[i])
            {
                Console.WriteLine($"({point.X}, {point.Y})");
            }
        }
    }
}
```


## Vorcyc.Mathematics.MachineLearning.Clustering.KMeansClusterer&lt;T> 类

Vorcyc.Mathematics.MachineLearning.Clustering.KMeansClusterer&lt;T> 是一个用于实现 K 均值聚类算法的类。

### 属性

#### 1. Task
- `public MachineLearningTask Task { get; }`
  - 获取 K 均值聚类的任务类型，支持聚类。

### 构造器

#### 1. KMeansClusterer
- `public KMeansClusterer(T[][] data, int numClusters, int maxIterations, T tolerance)`
  - 使用指定的数据、聚类数量、最大迭代次数和收敛容忍度初始化 KMeansClusterer 类的新实例。
  - 参数:
    - `data`: 要聚类的数据。
    - `numClusters`: 要创建的聚类数量。
    - `maxIterations`: 最大迭代次数。
    - `tolerance`: 收敛容忍度。

### 方法

#### 1. Cluster
- `public int[] Cluster()`
  - 执行 K 均值聚类算法。
  - 返回值: 每个数据点的聚类分配。

#### 2. InitClustering
- `private int[] InitClustering(int numData, int numClusters)`
  - 初始化聚类。
  - 参数:
    - `numData`: 数据的数量。
    - `numClusters`: 聚类的数量。
  - 返回值: 初始化的聚类分配。

#### 3. Allocate
- `private T[][] Allocate(int numRows, int numCols)`
  - 分配二维数组的空间。
  - 参数:
    - `numRows`: 行数。
    - `numCols`: 列数。
  - 返回值: 分配的二维数组。

#### 4. UpdateCentroids
- `private bool UpdateCentroids()`
  - 更新质心（聚类中心）。
  - 返回值: 是否成功更新质心。

#### 5. UpdateClustering
- `private bool UpdateClustering()`
  - 更新聚类分配。
  - 返回值: 是否成功更新聚类分配。

#### 6. Distance
- `private T Distance(T[] vector1, T[] vector2)`
  - 计算两个向量之间的欧几里得距离。
  - 参数:
    - `vector1`: 第一个向量。
    - `vector2`: 第二个向量。
  - 返回值: 两个向量之间的欧几里得距离。

#### 7. MinIndex
- `private int MinIndex(T[] distances)`
  - 找到数组中最小值的索引。
  - 参数:
    - `distances`: 表示距离的数组。
  - 返回值: 最小值的索引。

### 代码示例
以下是一个使用 KMeansClusterer&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning.Clustering;
public class KMeansClustererExample
{
    public static void Main()
    {
        // 定义数据点
        var data = new double[][]
        {
            new double[] { 1.0, 2.0 },
            new double[] { 2.0, 2.0 },
            new double[] { 2.0, 3.0 },
            new double[] { 8.0, 7.0 },
            new double[] { 8.0, 8.0 },
            new double[] { 25.0, 80.0 }
        };
        // 创建 KMeansClusterer 实例
        var kMeans = new KMeansClusterer<double>(data, 2, 100, 1e-6);

        // 执行聚类
        var clustering = kMeans.Cluster();

        // 输出聚类结果
        for (int i = 0; i < clustering.Length; i++)
        {
            Console.WriteLine($"Data point {i + 1} is in cluster {clustering[i] + 1}");
        }
    }
}
```


## Vorcyc.Mathematics.MachineLearning.Clustering.VectorQuantization&lt;T> 类

Vorcyc.Mathematics.MachineLearning.Clustering.VectorQuantization&lt;T> 是一个用于实现矢量量化算法的类。

### 属性

#### 1. Codebook
- `public IReadOnlyList<Vorcyc.Mathematics.LinearAlgebra.Vector<T>> Codebook { get; }`
  - 获取码书。

#### 2. Task
- `public MachineLearningTask Task { get; }`
  - 获取矢量量化的任务类型，支持聚类。

### 构造器

#### 1. VectorQuantization
- `public VectorQuantization(int codebookSize, int dimensions)`
  - 初始化 VectorQuantization 类的新实例。
  - 参数:
    - `codebookSize`: 码书的大小。
    - `dimensions`: 矢量的维度。

### 方法

#### 1. Train
- `public List<T> Train(IEnumerable<Vorcyc.Mathematics.LinearAlgebra.Vector<T>> data, int maxIterations = 100)`
  - 训练矢量量化模型。
  - 参数:
    - `data`: 训练数据，包含多个矢量。
    - `maxIterations`: 最大迭代次数。
  - 返回值: 每次迭代的误差列表。

#### 2. Predict
- `public Vorcyc.Mathematics.LinearAlgebra.Vector<T> Predict(Vorcyc.Mathematics.LinearAlgebra.Vector<T> vector)`
  - 根据输入矢量找到最近的码矢量。
  - 参数:
    - `vector`: 输入矢量。
  - 返回值: 最近的码矢量。

#### 3. SaveCodebook
- `public void SaveCodebook(string filePath)`
  - 将码书保存到文件中。
  - 参数:
    - `filePath`: 文件路径。

#### 4. LoadCodebook
- `public void LoadCodebook(string filePath)`
  - 从文件中加载码书。
  - 参数:
    - `filePath`: 文件路径。

### 代码示例
以下是一个使用 VectorQuantization&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using System.Collections.Generic;
using Vorcyc.Mathematics.MachineLearning.Clustering;
using Vorcyc.Mathematics.LinearAlgebra;
using System.Numerics;
public class VectorQuantizationExample
{
    public static void Main()
    {
        // 定义数据点
        var data = new List<Vector<double>> 
        { 
            new Vector<double>(new double[] { 1.0, 2.0 }), 
            new Vector<double>(new double[] { 2.0, 2.0 }),
            new Vector<double>(new double[] { 2.0, 3.0 }),
            new Vector<double>(new double[] { 8.0, 7.0 }),
            new Vector<double>(new double[] { 8.0, 8.0 }), 
            new Vector<double>(new double[] { 25.0, 80.0 }) 
        };
        // 创建矢量量化实例
        var vq = new VectorQuantization<double>(2, 2);

        // 训练模型
        var errors = vq.Train(data);

        // 输出训练误差
        Console.WriteLine("Training Errors:");
        foreach (var error in errors)
        {
            Console.WriteLine(error);
        }

        // 预测新矢量
        var newVector = new Vector<double>(new double[] { 3.0, 3.0 });
        var nearestCodeVector = vq.Predict(newVector);
        Console.WriteLine($"Nearest code vector to ({string.Join(", ", newVector.Elements)}): ({string.Join(", ", nearestCodeVector.Elements)})");

        // 保存码书
        vq.SaveCodebook("codebook.json");

        // 加载码书
        vq.LoadCodebook("codebook.json");
    }
}
```


## Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.FactorAnalysis&lt;T> 类

Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.FactorAnalysis&lt;T> 是一个用于执行因子分析的类。

### 属性

#### 1. Loadings
- `public Matrix<T> Loadings { get; private set; }`
  - 获取因子载荷矩阵。

#### 2. Communalities
- `public T[] Communalities { get; private set; }`
  - 获取共同性数组。

#### 3. SpecificVariances
- `public T[] SpecificVariances { get; private set; }`
  - 获取特异性方差数组。

#### 4. Task
- `public MachineLearningTask Task { get; }`
  - 获取因子分析的任务类型，支持降维。

### 构造器

#### 1. FactorAnalysis
- `public FactorAnalysis()`
  - 初始化 FactorAnalysis 类的新实例。

### 方法

#### 1. Analyze
- `public void Analyze(Matrix<T> data, int numFactors)`
  - 执行因子分析。
  - 参数:
    - `data`: 数据矩阵，每行代表一个样本，每列代表一个变量。
    - `numFactors`: 因子数量。

### 代码示例
以下是一个使用 FactorAnalysis&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning.DimensionalityReduction;
using Vorcyc.Mathematics.LinearAlgebra;
public class FactorAnalysisExample
{
    public static void Main()
    {
        // 定义数据矩阵
        var data = new Matrix<double>(
            new double[,] 
            {
                { 1.0, 2.0, 3.0 }, 
                { 2.0, 3.0, 4.0 }, 
                { 3.0, 4.0, 5.0 }, 
                { 4.0, 5.0, 6.0 }, 
                { 5.0, 6.0, 7.0 } 
            });
        // 创建因子分析实例
        var factorAnalysis = new FactorAnalysis<double>();

        // 执行因子分析
        factorAnalysis.Analyze(data, 2);

        // 输出因子载荷矩阵
        Console.WriteLine("Factor Loadings:");
        for (int i = 0; i < factorAnalysis.Loadings.Rows; i++)
        {
            for (int j = 0; j < factorAnalysis.Loadings.Columns; j++)
            {
                Console.Write($"{factorAnalysis.Loadings[i, j]} ");
            }
            Console.WriteLine();
        }

        // 输出共同性数组
        Console.WriteLine("Communalities:");
        foreach (var communality in factorAnalysis.Communalities)
        {
            Console.WriteLine(communality);
        }

        // 输出特异性方差数组
        Console.WriteLine("Specific Variances:");
        foreach (var specificVariance in factorAnalysis.SpecificVariances)
        {
            Console.WriteLine(specificVariance);
        }
    }
}
```


## Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.PCA&lt;TSelf> 类

Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.PCA&lt;TSelf> 是一个用于降维和特征提取的主成分分析 (PCA) 类。

### 属性

#### 1. Task
- `public MachineLearningTask Task { get; }`
  - 获取 PCA 的任务类型，支持降维。

### 构造器

#### 1. PCA
- `public PCA(TSelf[,] data)`
  - 初始化 PCA 类的新实例。
  - 参数:
    - `data`: 输入数据集，每行是一个样本，每列是一个特征。

### 方法

#### 1. Transform
- `public TSelf[,] Transform()`
  - 将原始数据转换为主成分。
  - 返回值: 转换后的主成分数据。

#### 2. GetExplainedVarianceRatio
- `public TSelf[] GetExplainedVarianceRatio()`
  - 获取解释的方差比例。
  - 返回值: 解释的方差比例数组。

### 代码示例
以下是一个使用 PCA&lt;TSelf> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning.DimensionalityReduction;
public class PCAExample
{
    public static void Main()
    {
        // 定义数据矩阵
        var data = new double[,]
        {
          { 1.0, 2.0, 3.0 },
          { 2.0, 3.0, 4.0 },
          { 3.0, 4.0, 5.0 },
          { 4.0, 5.0, 6.0 },
          { 5.0, 6.0, 7.0 }
        };
        // 创建 PCA 实例
        var pca = new PCA<double>(data);

        // 转换数据
        var transformedData = pca.Transform();

        // 输出转换后的数据
        Console.WriteLine("Transformed Data:");
        for (int i = 0; i < transformedData.GetLength(0); i++)
        {
            for (int j = 0; j < transformedData.GetLength(1); j++)
            {
                Console.Write($"{transformedData[i, j]} ");
            }
            Console.WriteLine();
        }

        // 输出解释的方差比例
        var explainedVarianceRatio = pca.GetExplainedVarianceRatio();
        Console.WriteLine("Explained Variance Ratio:");
        foreach (var ratio in explainedVarianceRatio)
        {
            Console.WriteLine(ratio);
        }
    }
}
```


## Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.TSNE&lt;T> 类

Vorcyc.Mathematics.MachineLearning.DimensionalityReduction.TSNE&lt;T> 是一个用于降维和数据可视化的 t-SNE 算法类。

### 属性

无公开属性。

### 构造器

#### 1. TSNE
- `public TSNE(int perplexity = 30, int maxIter = 1000, T learningRate = default)`
  - 初始化 TSNE 类的新实例。
  - 参数:
    - `perplexity`: 困惑度参数。
    - `maxIter`: 最大迭代次数。
    - `learningRate`: 学习率。

### 方法

#### 1. FitTransform
- `public Matrix<T> FitTransform(Matrix<T> data)`
  - 执行 t-SNE 算法并返回降维后的矩阵。
  - 参数:
    - `data`: 输入的高维数据矩阵。
  - 返回值: 降维后的矩阵。

### 代码示例
以下是一个使用 TSNE&lt;T> 类中多个方法的示例，并在示例中加入了注释：

```csharp
using System;
using Vorcyc.Mathematics.MachineLearning.DimensionalityReduction;
using Vorcyc.Mathematics.LinearAlgebra;
public class TSNEExample
{
    public static void Main()
    {
        // 定义数据矩阵
        var data = new Matrix<double>(
            new double[,]
            { 
                { 1.0, 2.0, 3.0 }, 
                { 2.0, 3.0, 4.0 }, 
                { 3.0, 4.0, 5.0 }, 
                { 4.0, 5.0, 6.0 }, 
                { 5.0, 6.0, 7.0 } 
            });
        // 创建 t-SNE 实例
        var tsne = new TSNE<double>();

        // 执行 t-SNE 算法
        var transformedData = tsne.FitTransform(data);

        // 输出降维后的数据
        Console.WriteLine("Transformed Data:");
        for (int i = 0; i < transformedData.Rows; i++)
        {
            for (int j = 0; j < transformedData.Columns; j++)
            {
                Console.Write($"{transformedData[i, j]} ");
            }
            Console.WriteLine();
        }
    }
}
```

# 距离度量类

## Vorcyc.Mathematics.MachineLearning.Distances.Angular&lt;TSelf> 类

### 描述
Angular 距离，或 Cosine 距离的正确度量版本。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 获取两个点之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.ArgMax&lt;TSelf> 类

### 描述
ArgMax 距离（L0 距离）。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.BrayCurtis&lt;TSelf> 类

### 描述
Bray-Curtis 距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Canberra&lt;TSelf> 类

### 描述
Canberra 距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Chebyshev&lt;TSelf> 类

### 描述
Chebyshev 距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Cosine&lt;TSelf> 类

### 描述
Cosine 距离。对于正确的距离度量，请参见 Angular 距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 获取两个点之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Dice&lt;TSelf> 类

### 描述
Dice 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Euclidean&lt;TSelf> 类

### 描述
欧几里得距离度量。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 获取两个点之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Hamming&lt;TSelf> 类

### 描述
汉明距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Hellinger&lt;TSelf> 类

### 描述
Hellinger 距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Jaccard&lt;TSelf> 类

### 描述
Jaccard（指数）距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 获取两个点之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Kulczynski&lt;TSelf> 类

### 描述
Kulczynski 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Levenshtein 类

### 描述
Levenshtein 距离。

### 方法
- `public double Distance(string x, string y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Manhattan&lt;TSelf> 类

### 描述
曼哈顿（也称为 Taxicab 或 L1）距离。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Matching&lt;TSelf> 类

### 描述
Matching 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Minkowski&lt;TNumber> 类

### 描述
Minkowski 距离是一个在范数向量空间中的度量，可以看作是欧几里得距离和曼哈顿距离的推广。

### 属性
- `public static TNumber Order { get; set; }`
  - 获取或设置此 Minkowski 距离的阶数 `p`。

### 方法
- `public static TNumber Distance(TNumber[] x, TNumber[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.PearsonCorrelation&lt;TSelf> 类

### 描述
Pearson 相关性相似度。

### 方法
- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.RogersTanimoto&lt;TSelf> 类

### 描述
Rogers-Tanimoto 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.RusselRao&lt;TSelf> 类

### 描述
Russel-Rao 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.SokalMichener&lt;TSelf> 类

### 描述
Sokal-Michener 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.SokalSneath&lt;TSelf> 类

### 描述
Sokal-Sneath 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.WeightedEuclidean&lt;TSelf> 类

### 描述
加权平方欧几里得距离和相似度。请注意，此距离不是度量，因为它不遵守三角不等式。

### 属性
- `public static TSelf[] Weights { get; set; }`
  - 获取或设置每个维度的权重。默认值是一个全为 1 的向量。

### 方法
- `public static void SetDimensions(int dimensions)`
  - 将 Weights 设置为指定维度的全 1 向量。
  - 参数:
    - `dimensions`: 数据集中的维度（列）数。

- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 获取两个点之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.WeightedSquareEuclidean&lt;TSelf> 类

### 描述
加权平方欧几里得距离和相似度。请注意，此距离不是度量，因为它不遵守三角不等式。

### 属性
- `public TSelf[] Weights { get; set; }`
  - 获取或设置每个维度的权重。默认值是一个全为 1 的向量。

### 方法
- `public static void SetDimensions(int dimensions)`
  - 将 Weights 设置为指定维度的全 1 向量。
  - 参数:
    - `dimensions`: 数据集中的维度（列）数。

- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static TSelf Similarity(TSelf[] x, TSelf[] y)`
  - 获取两个点之间的相似度。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间相似度的值。

---

## Vorcyc.Mathematics.MachineLearning.Distances.Yule&lt;TSelf> 类

### 描述
Yule 不相似度。

### 方法
- `public static TSelf Distance(TSelf[] x, TSelf[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的值。

- `public static double Distance(int[] x, int[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的双精度值。

- `public static float Distance(float[] x, float[] y)`
  - 计算点 `x` 和 `y` 之间的距离。
  - 参数:
    - `x`: 第一个点。
    - `y`: 第二个点。
  - 返回值: 表示 `x` 和 `y` 之间距离的单精度值。


