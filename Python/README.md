# Python Implementation – Handwritten Digit Recognition

## Overview
This folder contains the Python implementation of the Handwritten Digit Recognition project using a Neural Network.

The model is trained on the MNIST dataset to classify handwritten digits from 0 to 9.

## Technologies & Libraries
- **Python** – Main programming language.
- **TensorFlow / Keras** – Building and training the Neural Network.
- **NumPy** – Numerical operations and data processing.
- **Matplotlib** – Data visualization and plotting.
- **Scikit-learn** – Model evaluation and performance metrics.
- **Pillow (PIL)** – Image loading and preprocessing.

## Dataset
The implementation uses the MNIST dataset, which contains:

- 60,000 training images.
- 10,000 testing images.
- 28 × 28 pixel grayscale images.
- 10 classes representing digits from 0 to 9.

## Neural Network Architecture
The model is a Multi-Layer Perceptron (MLP) with the following architecture:
Input: 28 × 28 grayscale image
Flatten: Converts the image into a 784-element vector 
Dense: 128 neurons with ReLU activation 
Output: 10 neurons with Softmax activation 

## Implementation Workflow
1. **Data Loading:** Load the MNIST dataset.
2. **Preprocessing:** Normalize pixel values to the range [0, 1].
3. **Model Building:** Create the Neural Network architecture.
4. **Training:** Train the model using the Adam optimizer and Sparse Categorical Crossentropy loss function.
5. **Evaluation:** Evaluate performance using test data, accuracy, loss, classification report, and confusion matrix.
6. **Visualization:** Plot training and validation accuracy and loss.
7. **Custom Image Prediction:** Preprocess external handwritten digit images and use the trained model to predict the digit.

## Installation
Clone the repository:

```bash
git clone https://github.com/yosr1006/Handwritten-Digit-Recognition.git
```

Navigate to the Python folder:

```bash
cd Handwritten-Digit-Recognition/Python
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run
1. Open `handwritten_digits.ipynb` using Jupyter Notebook or Visual Studio Code.
2. Install the required dependencies.
3. Run the notebook cells in order.
4. The notebook will train and evaluate the model.
5. Use the custom image prediction section to test the model with handwritten digit images.

## Model & Results
The trained model is saved in:
`models/handwritten_digit_model.keras`

Training and evaluation visualizations are saved in the `results/` directory.


