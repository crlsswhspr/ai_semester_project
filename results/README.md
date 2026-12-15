
# Experimental Results

## Baseline Results

The `midterm/` directory contains exported results from our initial baseline experiments.

## Model Optimization

Model optimization results are documented in the corresponding notebooks.

[Model Optimization Notebooks](../notebooks/02_experiments/)

## Final Cross-validation

The final model was evaluated using five-fold patient-level cross-validation.

| Metric | Result |
|---|---:|
| Dice Present | 0.8076 |
| Dice All | 0.8934 |
| IoU Present | 0.7119 |
| False Positive Rate | 0.0730 |
| HD95 (2D) | 18.5583 mm |

[Combined Evaluation Notebook](../notebooks/03_final_model/final-b5-cv-merge.ipynb)

## Advanced Inference

Additional inference experiments and comparisons are documented in the corresponding notebooks.

[Advanced Inference Notebooks](../notebooks/04_advanced_inference/)

## Kaggle Results

Our final ensemble achieved the following scores:

| Metric | Score |
|---|---:|
| Public Score | **0.87110** |
| Private Score | **0.85869** |

The submission was successfully evaluated by Kaggle.

![Kaggle Submission Results](kaggle-score.png)

[Submission Notebook](../notebooks/05_submission/kaggle-submission.ipynb)

## Evaluation Metrics

| Metric | Description |
|---|---|
| Dice Present | Mask overlap on slices where the organ is present |
| Dice All | Mask overlap across all evaluated slices |
| IoU Present | Intersection over union on organ-present slices |
| False Positive Rate | Frequency of incorrect positive predictions |
| HD95 | 95th percentile distance between mask boundaries |

HD95 is calculated on 2D slices where both masks are nonempty.
