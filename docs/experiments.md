
# Experiments

## Overview

We conducted a series of experiments to understand which model and training configurations provide better segmentation results.
The experiments were organized into four main stages, followed by the final Kaggle submission.

## 1. Baseline Experiments

| Experiment | Purpose |
|---|---|
| [Midterm Baseline](../notebooks/01_baseline/midterm-baseline.ipynb) | Establish initial segmentation performance |
| [Initial Decoder Comparison](../notebooks/01_baseline/initial-decoder-comparison.ipynb) | Compare initial model architectures |

## 2. Model Optimization

| Experiment | Purpose |
|---|---|
| [Encoder Benchmark](../notebooks/02_experiments/encoder-benchmark.ipynb) | Compare encoders |
| [Decoder Benchmark](../notebooks/02_experiments/decoder-benchmark.ipynb) | Compare segmentation decoders |
| [Spatial Context Benchmark](../notebooks/02_experiments/spatial-context-benchmark.ipynb) | Compare the number of input slices |
| [Resolution Benchmark](../notebooks/02_experiments/resolution-benchmark.ipynb) | Compare image resolutions |
| [Loss Benchmark](../notebooks/02_experiments/loss-benchmark.ipynb) | Compare loss functions |
| [Sampling Benchmark](../notebooks/02_experiments/sampling-benchmark.ipynb) | Compare training sampling strategies |
| [Augmentation Benchmark](../notebooks/02_experiments/augmentation-benchmark.ipynb) | Compare data augmentation strategies |

## 3. Final Cross-validation

Based on the optimization experiments, we selected our final EfficientNet-B5 configuration and evaluated it across five patient-level folds.

| Folds | Notebook |
|---|---|
| 0–1 | [Final CV Folds 0–1](../notebooks/03_final_model/final-b5-cv-fold0-1.ipynb) |
| 2–3 | [Final CV Folds 2–3](../notebooks/03_final_model/final-b5-cv-fold2-3.ipynb) |
| 4 | [Final CV Fold 4](../notebooks/03_final_model/final-b5-cv-fold4.ipynb) |
| All folds | [Combined Evaluation](../notebooks/03_final_model/final-b5-cv-merge.ipynb) |

## 4. Advanced Inference

We investigated additional inference techniques to improve segmentation quality without retraining the models.

| Folds | Notebook |
|---|---|
| 0–1 | [Advanced Folds 0–1](../notebooks/04_advanced_inference/final-b5-advanced-fold0-1.ipynb) |
| 2–3 | [Advanced Folds 2–3](../notebooks/04_advanced_inference/final-b5-advanced-fold2-3.ipynb) |
| 4 | [Advanced Fold 4](../notebooks/04_advanced_inference/final-b5-advanced-fold4.ipynb) |

## 5. Kaggle Submission

The final submission combines predictions from all five trained models.

| Metric | Score |
|---|---:|
| Public Score | 0.87110 |
| Private Score | 0.85869 |

[Submission Notebook](../notebooks/05_submission/kaggle-submission.ipynb)

## Evaluation Metrics

We use the following metrics to evaluate segmentation quality:

- Dice Present
- Dice All
- Intersection over Union (IoU)
- False Positive Rate
- HD95

## Evaluation Protocol

We use three types of evaluation:

- Benchmark results help us choose the best model configuration.
- Calibration results help us select model checkpoints and adjust prediction parameters.
- Outer fold results show how well the model performs on unseen patients.
