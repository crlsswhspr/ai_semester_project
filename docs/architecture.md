
# Model Architecture and Pipeline

## Overview

The final model performs multi-class segmentation of gastrointestinal organs in abdominal MRI images using a 2.5D approach.

Instead of processing each MRI slice independently, the model receives seven neighboring slices and predicts segmentation masks for the central slice.

## Architecture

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

### Input

- Seven neighboring MRI slices
- Resolution: 512 × 512
- Normalized pixel intensities

### Encoder

EfficientNet-B5 extracts hierarchical features from MRI images.

Pretrained ImageNet weights are used to initialize the encoder.

### Decoder

The shared pyramid decoder combines features from different encoder levels and restores spatial information required for pixel-level segmentation.

### Output

The model predicts three segmentation masks:

- Large bowel
- Small bowel
- Stomach

An organ presence classifier estimates whether each organ is present in the central slice.

## Training Strategy

The training pipeline uses:

- AdamW optimizer
- Dice and Binary Cross-Entropy loss
- Data augmentation
- Foreground-aware sampling
- Increased sampling of small bowel examples
- Early stopping
- Best-checkpoint selection

## Cross-validation

We use five outer folds grouped by patient.

For each fold, the data is divided into:

1. Training patients
2. Inner calibration patients
3. Held-out outer evaluation patients

The inner calibration set is used for checkpoint selection and inference parameter optimization.

The outer fold is used for final evaluation.

## Post-processing

The inference pipeline includes:

- Test-Time Augmentation
- Probability thresholding
- Organ-presence gating
- Small-component removal

Advanced experiments additionally investigate 3D connected-component filtering.

## Evaluation

Predicted masks are restored to their original image resolution and evaluated using Dice, IoU, Precision, Recall, False Positive Rate and HD95.

Out-of-fold predictions are combined to obtain the final cross-validation results.
