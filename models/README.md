
# Model Checkpoints

## Final Model

Our final model uses an EfficientNet-B5 encoder, a shared pyramid decoder, and seven-slice 2.5D input.

Five models were trained using patient-level cross-validation.

## Training Notebooks

| Folds | Notebook |
|---|---|
| 0–1 | [Final CV Folds 0–1](../notebooks/03_final_model/final-b5-cv-fold0-1.ipynb) |
| 2–3 | [Final CV Folds 2–3](../notebooks/03_final_model/final-b5-cv-fold2-3.ipynb) |
| 4 | [Final CV Fold 4](../notebooks/03_final_model/final-b5-cv-fold4.ipynb) |

## Model Storage

Trained model checkpoints and additional outputs are stored privately on Kaggle.

The models can be recreated by running the corresponding training notebooks with the competition dataset and a GPU accelerator.

## Model Ensemble

The five trained models are combined in the final Kaggle submission pipeline.

See the [Submission Notebook](../notebooks/05_submission/kaggle-submission.ipynb).
