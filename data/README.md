
# Dataset

## Data Source

This project uses the UW-Madison GI Tract Image Segmentation dataset.

Competition page:

https://www.kaggle.com/competitions/uw-madison-gi-tract-image-segmentation

## Dataset Description

The dataset contains abdominal MRI slices and segmentation annotations for three gastrointestinal organs:

- Large bowel
- Small bowel
- Stomach

Segmentation masks are provided using Run-Length Encoding (RLE).

## Data Preprocessing

The preprocessing pipeline includes:

- MRI image loading
- RLE mask decoding
- Intensity normalization
- Image resizing
- Neighboring slice selection
- Patient-level data splitting

## Data Storage

Raw MRI images and downloaded datasets are not included in this repository due to their size and data-use restrictions.
