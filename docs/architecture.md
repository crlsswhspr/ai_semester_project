
# Model Architecture

## Overview

Our final segmentation model combines seven-slice 2.5D input, an EfficientNet-B5 encoder, a shared pyramid decoder, and an additional organ presence classifier.

The model predicts segmentation masks for the large bowel, small bowel, and stomach.

## Architecture Diagram

```mermaid
flowchart TD
    A[Input: 7 MRI slices] --> B[EfficientNet-B5 Encoder]
    B --> C[Multi-scale Features]
    C --> D[Shared Pyramid Decoder]
    D --> E[Large Bowel Mask]
    D --> F[Small Bowel Mask]
    D --> G[Stomach Mask]
    B --> H[Organ Presence Classifier]
```

## 2.5D Input

The model receives seven neighboring MRI slices instead of a single image.

This provides additional spatial information and helps the model understand the structure of the organs.

The segmentation masks are predicted for the central slice.

## Encoder

EfficientNet-B5 extracts image features at different spatial scales.

It was selected based on our encoder comparison experiments.

## Shared Pyramid Decoder

The decoder combines features from different encoder levels to reconstruct detailed segmentation masks.

A shared decoder is used to predict all three organ masks.

## Organ Presence Classifier

An additional classification head predicts whether each organ is present in the target slice.

This helps the model learn organ presence and reduce incorrect segmentation predictions.

## Final Configuration

| Parameter | Value |
|---|---|
| Encoder | EfficientNet-B5 |
| Decoder | Shared Pyramid Decoder |
| Input slices | 7 |
| Image size | 512 × 512 |
| Segmentation classes | 3 |
| Auxiliary task | Organ presence classification |
| Cross-validation folds | 5 |

## Training and Evaluation

Each fold contains separate groups of patients for:

- Training the model
- Selecting the best checkpoint and prediction parameters
- Evaluating performance on unseen patients

## Advanced Inference

We explored additional techniques to improve predictions:

- Test-time augmentation
- Prediction parameter optimization
- Optional 3D filtering

These techniques use existing trained models without additional training.

## Final Ensemble

Predictions from the five trained models are combined to produce the final Kaggle submission.
