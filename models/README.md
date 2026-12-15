
# Model Checkpoints

## Final Model

The final model uses an EfficientNet-B5 encoder, a shared pyramid decoder, and seven-slice 2.5D input.

Five models were trained using patient-level cross-validation.

## Model Storage

Model weights, checkpoints, and additional generated artifacts are stored privately on Kaggle and are not included in this repository.

## Training Notebooks

| Folds | Notebook |
|---|---|
| 0–1 | [Final CV Folds 0–1](../notebooks/03_final_model/final-b5-cv-fold0-1.ipynb) |
| 2–3 | [Final CV Folds 2–3](../notebooks/03_final_model/final-b5-cv-fold2-3.ipynb) |
| 4 | [Final CV Fold 4](../notebooks/03_final_model/final-b5-cv-fold4.ipynb) |

## Reproducing the Models

The models can be reproduced by running the corresponding training notebooks using the original competition dataset and a GPU accelerator.
Model implementations and training configurations are available in the notebooks.
