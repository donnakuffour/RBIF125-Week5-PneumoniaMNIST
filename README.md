# RBIF 125 - Week 5 Assignment
## Binary Classification of Chest X-Rays Using CNN

### Author
Donna Kuffour

### Project Overview
This project applies deep learning to the binary classification
of chest X-ray images using the PneumoniaMNIST dataset from
MedMNIST. A Convolutional Neural Network (CNN) implemented
in PyTorch is used to classify images as normal or pneumonia.

### Objectives
- Develop a CNN for biomedical image classification.
- Train, validate, and evaluate the deep learning model.
- Evaluate classification performance using multiple metrics.
- Apply Git and GitHub version control workflows.
- Demonstrate branching, pull requests, and code reversion.

### Dataset
PneumoniaMNIST contains 5,856 grayscale chest X-ray images
with a resolution of 28 x 28 pixels.

| Dataset Split | Number of Images |
|---------------|-----------------:|
| Training      | 4708             |
| Validation    | 524              |
| Testing       | 624              |
| Total         | 5856             |

Classification labels:
- 0: Normal
- 1: Pneumonia

The official dataset splits are used for training,
validation, and final testing.

### Model Architecture
A Convolutional Neural Network is used to extract spatial
features from chest X-ray images and perform binary
classification.

### Tools and Technologies
- Python
- PyTorch
- Torchvision
- MedMNIST
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Git and GitHub

### Model Evaluation
Model performance is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

Actual training and evaluation results are provided in
the executed Jupyter notebook.

### Project Files
- Dkuffour_RBIF_125_Week_5_Part_3_asgnmt.ipynb:
  Model development, training, validation, and evaluation.
- README.md: Project documentation.

### Google Colab Notebook
[Open the Google Colab Notebook](https://colab.research.google.com/drive/1zfaXxEedV8tIaf6XUnWs3prEJqqJjSFo?usp=sharing)

### Reproducibility
1. Open the notebook in Google Colab.
2. Select a GPU runtime if available.
3. Run all notebook cells.
4. Review the training, validation, and test results.

### Version Control
Git and GitHub are used to track project changes,
manage experimental branches, review changes through
pull requests, and demonstrate recovery using git revert.

### References
- MedMNIST: https://medmnist.com/
- MedMNIST GitHub: https://github.com/MedMNIST/MedMNIST
- PyTorch: https://pytorch.org/

### Disclaimer
This project is intended for educational and research
purposes only and is not intended for clinical diagnosis.
