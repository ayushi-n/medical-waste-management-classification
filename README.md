# Medical Waste Management Classification using Deep Learning

## Project Overview

Medical waste plays a critical role in healthcare safety and environmental protection. Improper segregation and disposal of medical waste can lead to severe health hazards and environmental pollution.

This project presents a Deep Learning-based Medical Waste Classification System that automatically classifies different categories of medical waste using Convolutional Neural Networks (CNNs). Multiple state-of-the-art CNN architectures were implemented, trained, evaluated, and compared to identify the best-performing model for medical waste image classification.

---

# Features

- Automated medical waste image classification
- Comparison of five popular CNN architectures
- Performance evaluation using multiple metrics
- Training and validation accuracy analysis
- Confusion matrix visualization
- Model performance comparison
- Well-structured and reproducible implementation

---

# Objectives

- Automate medical waste classification using Deep Learning.
- Reduce manual effort in waste segregation.
- Compare multiple CNN architectures.
- Evaluate model performance using standard evaluation metrics.
- Identify the best-performing model for medical waste classification.

---

# Dataset Information

- **Dataset Type:** Medical Waste Image Dataset
- **Number of Classes:** 23
- **Image Format:** JPG / PNG
- **Task:** Multi-class Image Classification

> **Note:** The complete dataset is not included in this repository due to its size. A few representative sample images are provided in the `dataset_sample/` folder.

---

# Deep Learning Models Used

- MobileNetV2
- VGG16
- DenseNet121
- InceptionV3
- EfficientNetB0

---

# Tech Stack

### Programming Language

- Python

### Deep Learning

- TensorFlow
- Keras

### Libraries

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV

### Development Environment

- Google Colab
- Jupyter Notebook

---

# Repository Structure

```text
medical-waste-management-classification/

├── README.md
├── requirements.txt
├── dataset_sample/
├── models/
│   ├── mobilenetv2/        # mobilenetv2.ipynb + mobilenetv2.py
│   ├── vgg16/
│   ├── densenet121/
│   ├── inceptionv3/
│   └── efficientnetb0/
└── results/
    ├── comparison/         # cross-model comparison graphs
    └── <model>/            # accuracy, loss and confusion-matrix plots per model
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/ayushi-n/medical-waste-management-classification.git
```

Navigate into the project directory:

```bash
cd medical-waste-management-classification
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

# How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Open any model notebook in `models/` (for example `models/densenet121/densenet121.ipynb`) using Jupyter Notebook or Google Colab.
4. Execute the notebook cells sequentially.
5. Train the selected CNN model.
6. Evaluate the model performance.
7. Compare the results with other models.

---

# Results

The project includes:

- Training Accuracy Curves
- Training Loss Curves
- Confusion Matrices
- Precision Scores
- Recall Scores
- F1 Scores
- Comparative Performance Analysis

All generated graphs are available inside the `results/` directory.

---

# Model Performance Comparison

The following CNN architectures were compared:

- MobileNetV2
- VGG16
- DenseNet121
- InceptionV3
- EfficientNetB0

Performance comparison includes:

- Accuracy
- Precision
- Recall
- F1 Score
- Overall Model Performance

### Results

Test accuracy on 1,920 held-out images (23 classes):

| Model | Test accuracy |
|---|---|
| DenseNet121 | **90.6%** |
| InceptionV3 | 89.5% |
| EfficientNetB0 | 89.5% |
| MobileNetV2 | 83.4% |
| VGG16 | 79.9% |

DenseNet121 performed best. Per-model accuracy, loss and confusion-matrix plots are in
[`results/`](results/), and the full training logs are in each model's notebook in
[`models/`](models/).

---

# Future Improvements

- Deploy the model as a web application.
- Integrate real-time image classification.
- Expand the dataset with additional waste categories.
- Optimize models for faster inference.
- Explore Vision Transformers (ViTs) and newer architectures.

---

# Applications

- Hospitals
- Clinics
- Healthcare Centers
- Biomedical Waste Management
- Environmental Monitoring
- Smart Waste Segregation Systems

---

# Author

**Ayushi N**

B.Tech in Artificial Intelligence and Robotics

Dayananda Sagar University

GitHub: https://github.com/ayushi-n

---

# License

This project is licensed under the [MIT License](LICENSE).

---

## If you found this project helpful, consider giving it a star!