# CNN Model Improvement Experiment

## Experiment 1: Dropout Regularization

### Objective

Investigate whether increasing the dropout rate from 0.30
to 0.50 improves CNN generalization and classification
performance on the PneumoniaMNIST dataset.

### Hypothesis

Increasing dropout regularization may reduce overfitting
by preventing excessive dependence on individual neurons
during training.

### Experimental Configuration

| Parameter | Baseline | Experiment |
|---|---|---|
| Dropout rate | 0.30 | 0.50 |
| Trainable parameters | 219649 | 219649 |
| Optimizer | Adam | Adam |
| Learning rate | 0.001 | 0.001 |
| Random seed | 42 | 42 |
| Training epochs | 12 | 12 |
| Early stopping patience | 4 | 4 |
| Loss function | Weighted BCEWithLogitsLoss | Weighted BCEWithLogitsLoss |

The dropout rate was the only substantive change to the
model training code.

### Validation Results

Metrics are reported at the checkpoint selected by
minimum validation loss.

| Metric | Baseline | Experiment |
|---|---:|---:|
| Best checkpoint epoch | 10 | 12 |
| Training loss | 0.0457 | 0.0422 |
| Validation loss | 0.0506 | 0.0456 |
| Training accuracy | 0.9679 | 0.9694 |
| Validation accuracy | 0.9618 | 0.9637 |
| Validation ROC-AUC | 0.9951 | 0.9952 |

### Held-Out Test Results

| Metric | Baseline | Experiment |
|---|---:|---:|
| Accuracy | 0.8750 | 0.8878 |
| Precision | 0.8436 | 0.8620 |
| Recall/Sensitivity | 0.9821 | 0.9769 |
| Specificity | 0.6966 | 0.7393 |
| F1-score | 0.9076 | 0.9159 |
| ROC-AUC | 0.9428 | 0.9440 |
| Test loss | 0.4084 | 0.4029 |

### Confusion Matrix

| Classification | Baseline | Experiment |
|---|---:|---:|
| True negatives | 163 | 173 |
| False positives | 71 | 61 |
| False negatives | 7 | 9 |
| True positives | 383 | 381 |

### Discussion

Increasing dropout from 0.30 to 0.50 reduced the best
validation loss by approximately 9.88%.

The experimental model improved held-out test accuracy
from 87.50% to 88.78%, precision from 84.36% to 86.20%,
and specificity from 69.66% to 73.93%.

The F1-score increased from 0.9076 to 0.9159, while
ROC-AUC increased from 0.9428 to 0.9440.

However, pneumonia sensitivity decreased slightly from
98.21% to 97.69%. The experimental model reduced false
positives from 71 to 61 but increased false negatives
from 7 to 9.

These results suggest improved overall generalization,
with a small trade-off in pneumonia sensitivity.

### Conclusion

The 0.50 dropout model achieved lower validation loss
and modestly improved overall classification performance.

The findings support the hypothesis that stronger dropout
regularization may improve generalization. However, this
comparison represents a single training run per
configuration. Additional random seeds and independent
validation would be required to establish robustness.

The models are intended for educational purposes and
are not clinically validated diagnostic tools.

### Google Colab Notebooks

Baseline:
https://colab.research.google.com/drive/1zfaXxEedV8tIaf6XUnWs3prEJqqJjSFo

Experiment:
https://colab.research.google.com/drive/1v8f0dTB4Mof06M6owTPikKWSPymbMXCm

### Version Control

The experiment was developed on the
feature/cnn-dropout-experiment branch.

The experiment will be merged through a GitHub pull
request. A subsequent Git revert will demonstrate
reproducibility and rollback of model changes while
preserving the Git commit history.

The revert is an educational version control exercise,
not evidence that the experimental model failed.
