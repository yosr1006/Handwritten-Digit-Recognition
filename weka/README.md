# Weka Implementation – Handwritten Digit Recognition

## Overview
This folder contains the Weka implementation of the Handwritten Digit Recognition project using the MultilayerPerceptron classifier.

The goal is to classify handwritten digits (0–9) using the MNIST dataset.

## Dataset Preparation
The MNIST dataset was loaded and preprocessed using Python.

- 54,000 training images.
- 10,000 testing images.
- Each image contains 28 × 28 grayscale pixels.
- Each image was flattened into 784 numerical features.
- Pixel values were normalized to the range [0, 1].

The processed data was exported into ARFF format for Weka.

## Neural Network Classifier
**Algorithm:** MultilayerPerceptron

**Configuration:**
- Hidden Layers: 128
- Learning Rate: 0.3
- Momentum: 0.2
- Training Time: 10

## Files
- `wekaDataset.ipynb`: Dataset preparation and ARFF generation.
- `MNIST_MultilayerPerception.model`: Trained Weka model.
- `Weka_MNIST_Results.txt`: Model evaluation results.
- `mnist_train.arff`: Training dataset.
- `mnist_test.arff`: Testing dataset.

## Evaluation
The model was evaluated using a separate test dataset.

Evaluation metrics include:
- Accuracy
- Kappa Statistic
- Mean Absolute Error
- Root Mean Squared Error
- Confusion Matrix

Actual evaluation results will be documented here after the final Weka run.

## Tools Used
- Python
- TensorFlow / Keras (Dataset preparation)
- Weka
- MNIST Dataset
