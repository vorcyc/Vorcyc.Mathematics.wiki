Location: [Home](HOME.md) / [Deep learning](Module_DeepLearning.md)

# Deep learning module (0.9)

Differentiable stack: `BatchTensor` (NHWC), `Sequential` / `BatchSequential`, `CnnMlpModel`, 20+ batch layers, `Trainer.Fit*` (`FitBatched`, `FitCnnMlp`, `FitBatchSequential`, …), losses, Adam/SGD, **ModelSerializer v3** (VMDL), and `AudioTrainingSamples` integration.

Optional `computingContext` on training methods; batch layer forwards respect [`ComputingContext`](Module_ComputingContext.md).

Legacy static `Layers` helpers remain for compatibility.

## API reference

See NuGet XML documentation and source under `shared projects/DeepLearning/`.
