
# GI Tract MRI Segmentation

**AI Semester Project | Ukrainian Catholic University | 2026**

## Project Overview

This project focuses on automatic segmentation of gastrointestinal organs in abdominal MRI images:

- Large bowel
- Small bowel
- Stomach

Our goal is to explore how model architecture, spatial context, training strategies, and inference techniques affect segmentation quality.

We started with baseline models, conducted a series of optimization experiments, trained our final model using five-fold cross-validation, and evaluated the solution on Kaggle.

## Dataset

We use the [UW-Madison GI Tract Image Segmentation dataset](https://www.kaggle.com/competitions/uw-madison-gi-tract-image-segmentation).

The dataset contains:

- 85 patients
- 38,496 MRI slices
- Three segmentation classes
- Masks encoded using Run-Length Encoding (RLE)

Data splitting is performed at the patient level to avoid data leakage.

See [Dataset Information](data/README.md).

## Methodology

### 1. Baseline Models

We started with 2D and 2.5D segmentation models based on U-Net and ResNet34.

### 2. Model Optimization

We conducted experiments to compare:

- Encoders
- Decoders
- Spatial context
- Image resolution
- Loss functions
- Sampling strategies
- Data augmentation

### 3. Final Model

Based on our experiments, we selected the following configuration:

| Component | Configuration |
|---|---|
| Encoder | EfficientNet-B5 |
| Decoder | Shared Pyramid Decoder |
| Input | Seven-slice 2.5D |
| Image resolution | 512 × 512 |
| Output classes | 3 |
| Auxiliary task | Organ presence classification |
| Evaluation | 5-fold patient-level cross-validation |

### 4. Advanced Inference

We explored additional inference techniques, including test-time augmentation and 3D filtering, to improve predictions without retraining the models.

### 5. Kaggle Submission

Predictions from the five trained models were combined to generate the final competition submission.

## Project Pipeline

```mermaid
flowchart TD
    A[MRI Dataset] --> B[Data Preprocessing]
    B --> C[Baseline Models]
    C --> D[Model Optimization]
    D --> E[Final EfficientNet-B5 Model]
    E --> F[5-fold Cross-validation]
    F --> G[Advanced Inference]
    G --> H[Model Ensemble]
    H --> I[Kaggle Submission]
```

## Results

### Cross-validation Results

The following results were obtained by combining the evaluation results from all five folds of the original final model.

| Organ | Dice Present | Dice All |
|---|---:|---:|
| Large bowel | 0.8384 | 0.8793 |
| Small bowel | 0.7430 | 0.8631 |
| Stomach | 0.8413 | 0.9379 |
| **Macro Average** | **0.8076** | **0.8934** |

Additional metrics:

| Metric | Result |
|---|---:|
| Macro IoU Present | 0.7119 |
| False Positive Rate | 0.0730 |
| HD95 (2D) | 18.5583 mm |

Detailed results are available in the [Final CV Merge Notebook](notebooks/03_final_model/final-b5-cv-merge.ipynb).

### Kaggle Results

Our final ensemble achieved the following competition scores:

| Metric | Score |
|---|---:|
| **Public Score** | **0.87110** |
| **Private Score** | **0.85869** |

The submission was successfully evaluated by Kaggle.

![Kaggle Submission Results](results/kaggle-score.png)

See the [Kaggle Submission Notebook](notebooks/05_submission/kaggle-submission.ipynb).

## Repository Structure

| Directory | Description |
|---|---|
| `notebooks/01_baseline/` | Initial segmentation experiments |
| `notebooks/02_experiments/` | Model optimization |
| `notebooks/03_final_model/` | Final training and evaluation |
| `notebooks/04_advanced_inference/` | Inference improvements |
| `notebooks/05_submission/` | Kaggle submission pipeline |
| `data/` | Dataset information |
| `models/` | Model checkpoint information |
| `docs/` | Project documentation |
| `results/` | Experimental results |

## How to Run

### Step 1. Dataset and Environment

Obtain access to the competition dataset on Kaggle.

The notebooks were developed using Google Colab and Kaggle with GPU acceleration.

Main dependencies can be installed using:

```bash
pip install -r requirements.txt
```

Additional setup instructions are provided in the notebooks.

### Step 2. Baseline Experiments

Run the notebooks in `notebooks/01_baseline/` using Google Colab with GPU acceleration.

Configure the Kaggle API token when required.

### Step 3. Model Optimization

Run the notebooks in `notebooks/02_experiments/`.

Start with the encoder benchmark, followed by the remaining optimization experiments.

Attach the competition dataset and previous experiment outputs where required.

### Step 4. Final Model Training

Run the three training notebooks in `notebooks/03_final_model/`.

Folds 0–3 use a maximum of 10 epochs, while Fold 4 uses a maximum of 8 epochs.

Early stopping patience is set to 4.

Save the generated checkpoints and training outputs.

### Step 5. Final Evaluation

Run `final-b5-cv-merge.ipynb` using the outputs from all five folds.

### Step 6. Advanced Inference

Run the notebooks in `notebooks/04_advanced_inference/` using the corresponding trained models.

No additional training is required.

### Step 7. Kaggle Submission

Run `notebooks/05_submission/kaggle-submission.ipynb` using the checkpoints and inference configurations from all five folds.

Adjust the input paths according to your Kaggle environment.

## Reproducibility

The repository includes model implementations, training configurations, experiment notebooks, saved notebook outputs, and project documentation.

Model checkpoints are stored privately on Kaggle and can be recreated by running the training notebooks before performing inference.


## Limitations

Fold 0 was used during model selection, so the cross-validation results are not fully independent. The project is intended for academic research.

## Documentation

- [Model Architecture](docs/architecture.md)
- [Experiments](docs/experiments.md)
- [AI Usage](docs/ai_usage.md)
- [Team Contributions](docs/contributions.md)
- [Model Checkpoints](models/README.md)
- [Experimental Results](results/README.md)

## References

- [UW-Madison GI Tract Image Segmentation](https://www.kaggle.com/competitions/uw-madison-gi-tract-image-segmentation)
- [Bridging 2D and 3D Segmentation Networks for Computation-Efficient Volumetric Medical Image Segmentation](https://arxiv.org/abs/2010.06163)
- [nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation](https://www.nature.com/articles/s41592-020-01008-z)
- [EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks](https://arxiv.org/abs/1905.11946)
