
# Dataset

## Data Source

This project uses the [UW-Madison GI Tract Image Segmentation dataset](https://www.kaggle.com/competitions/uw-madison-gi-tract-image-segmentation).

## Dataset Overview

- 85 patients
- 38,496 MRI slices
- Grayscale abdominal MRI images
- Three segmentation classes

The target organs are:

- Large bowel
- Small bowel
- Stomach

Segmentation masks are provided using Run-Length Encoding (RLE).

## Data Access

The dataset is available through Kaggle.

To access it:

1. Open the competition page.
2. Accept the competition rules.
3. Download the dataset or attach it to a Kaggle notebook.

The dataset can also be downloaded using the Kaggle API:

```bash
kaggle competitions download -c uw-madison-gi-tract-image-segmentation
```

## Data Preprocessing

The preprocessing pipeline includes:

- Loading MRI images
- Image normalization
- RLE mask decoding
- Image and mask resizing
- Neighboring slice selection
- Data augmentation during training

## Data Splitting

We use patient-level splitting to keep images from the same patient within the same data subset.

The final model is evaluated using five-fold cross-validation.
