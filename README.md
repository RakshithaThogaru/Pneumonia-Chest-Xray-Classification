# Pneumonia Detection from Chest X-ray Images

## Project Overview

This project focuses on detecting pneumonia from chest X-ray images using Deep Learning and Convolutional Neural Networks (CNN). The objective is to classify chest X-ray images into two categories: **Normal** and **Pneumonia**.

The project involves image preprocessing, exploratory data analysis, duplicate detection, CNN model development, data augmentation and model performance evaluation.

## Business Objective

To develop a machine learning model capable of identifying pneumonia from chest X-ray images and distinguishing between normal and pneumonia-affected cases.

## Dataset Description

- **Dataset:** Chest-Xray-2
- **Source:** DataMites project dataset
- **Image Categories:** Normal and Pneumonia
- **Initial Images:** 5,856
- **Images After Duplicate Removal:** 5,824
- **Image Size:** 128 × 128 pixels (preprocessed)

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Dataset download and extraction.
2. Data exploration and class distribution analysis.
3. Image quality checks and duplicate detection.
4. Image preprocessing, grayscale conversion and resizing.
5. Pixel normalization and aspect-ratio preservation.
6. Training, validation and testing dataset splitting.
7. Baseline CNN model development.
8. Augmented CNN model development.
9. Model comparison and performance evaluation.
10. Final model selection based on validation AUC.

## Models Implemented

### 1. Baseline CNN

Developed a Convolutional Neural Network using convolution layers, batch normalization, max pooling, global average pooling, dense layers and dropout.

### 2. Augmented CNN

Developed a second CNN model using data augmentation techniques, including:
- Rotation
- Zoom
- Translation
- Contrast adjustment

Horizontal flipping was avoided because it is not anatomically realistic for chest X-ray images.

## Model Performance

The two models were evaluated using accuracy, precision, sensitivity, specificity and ROC-AUC.

| Evaluation Metric | Baseline CNN | Augmented CNN |
|---|---:|---:|
| Test Accuracy | 96.88% | 95.12% |
| Sensitivity | 98.40% | 94.65% |
| Specificity | 92.36% | 96.50% |
| Test AUC | 0.9929 | 0.9923 |

### Final Model Selection

The Baseline CNN was selected based on its higher validation AUC of 0.9935.

It achieved **96.88% test accuracy and 0.9929 test AUC**.

## Key Learnings

- Understanding image preprocessing techniques for deep learning.
- Working with medical image datasets.
- Developing and comparing CNN architectures.
- Understanding the importance of sensitivity and specificity.
- Evaluating classification models using ROC-AUC and confusion matrices.
- Learning how data augmentation affects model performance.

## Limitations

- Results are specific to the dataset used in this project.
- External hospital validation has not been performed.
- Resizing images to 128 × 128 pixels may result in loss of fine image details.
- Clinical validation is required before any real-world medical application.

## Future Scope

- Experimenting with transfer learning architectures.
- Evaluating larger image resolutions.
- Exploring model interpretability techniques such as Grad-CAM.

## Repository Contents

- `Pneumonia_Chest_Xray_Classification1.ipynb` – Complete project implementation and analysis.
- `README.md` – Project documentation.

## Disclaimer

This project is developed for educational and academic purposes only. It is not intended to replace professional medical diagnosis or clinical decision-making.
