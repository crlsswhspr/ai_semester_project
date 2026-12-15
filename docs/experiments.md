
# Experiment Documentation

## Research Objective

The objective of our experiments was to identify an effective configuration for gastrointestinal organ segmentation in MRI images.

We investigated architecture choices, spatial context, training strategies and inference-time optimization.

## Experiment Overview

| Experiment | Purpose | Notebook |
|---|---|---|
| Baseline | Compare 2D and 2.5D segmentation | [Notebook](../notebooks/01_baseline/midterm-baseline.ipynb) |
| Initial decoder comparison | Explore segmentation architectures | [Notebook](../notebooks/01_baseline/initial-decoder-comparison.ipynb) |
| Encoder benchmark | Compare feature extraction architectures | [Notebook](../notebooks/02_experiments/encoder-benchmark.ipynb) |
| Decoder benchmark | Compare decoder architectures | [Notebook](../notebooks/02_experiments/decoder-benchmark.ipynb) |
| Spatial context | Evaluate the number of input slices | [Notebook](../notebooks/02_experiments/spatial-context-benchmark.ipynb) |
| Resolution | Evaluate input image resolution | [Notebook](../notebooks/02_experiments/resolution-benchmark.ipynb) |
| Loss function | Compare optimization objectives | [Notebook](../notebooks/02_experiments/loss-benchmark.ipynb) |
| Sampling | Investigate foreground and class-aware sampling | [Notebook](../notebooks/02_experiments/sampling-benchmark.ipynb) |
| Augmentation | Evaluate data augmentation strategies | [Notebook](../notebooks/02_experiments/augmentation-benchmark.ipynb) |

## Final Model Selection

Based on the development experiments, we selected:

- EfficientNet-B5 encoder
- Shared pyramid decoder
- Seven-slice 2.5D input
- 512 × 512 resolution
- Combined Dice and BCE loss
- Foreground-aware sampling
- Data augmentation

## Final Cross-validation

The selected model was evaluated across five patient-level outer folds.

| Folds | Training notebook |
|---|---|
| 0–1 | [Notebook](../notebooks/03_final_model/final-b5-cv-fold0-1.ipynb) |
| 2–3 | [Notebook](../notebooks/03_final_model/final-b5-cv-fold2-3.ipynb) |
| 4 | [Notebook](../notebooks/03_final_model/final-b5-cv-fold4.ipynb) |

The results are combined in the [CV merge notebook](../notebooks/03_final_model/final-b5-cv-merge.ipynb).

## Advanced Inference Experiments

Advanced inference experiments evaluate additional prediction and post-processing strategies using the trained model checkpoints.

| Folds | Notebook |
|---|---|
| 0–1 | [Notebook](../notebooks/04_advanced_inference/final-b5-advanced-fold0-1.ipynb) |
| 2–3 | [Notebook](../notebooks/04_advanced_inference/final-b5-advanced-fold2-3.ipynb) |
| 4 | [Notebook](../notebooks/04_advanced_inference/final-b5-advanced-fold4.ipynb) |


## Evaluation Protocol

We use three types of evaluation:

- Benchmark results help us choose the best model configuration.
- Calibration results help us select the best model checkpoint and adjust prediction parameters.
- Outer fold results show how well the model performs on patients it has not seen before.

## Experiment Limitations

We used Fold 0 experiments to choose our final model architecture. We then evaluated the selected configuration across all five folds.
Since Fold 0 influenced our model selection, the final cross-validation results are not fully independent.
