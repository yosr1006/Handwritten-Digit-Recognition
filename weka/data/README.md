# Dataset Files

This folder is reserved for the dataset files used in the Weka implementation of the MNIST Handwritten Digit Recognition project.

## Dataset
We use the MNIST Handwritten Digits Dataset, which contains grayscale images of handwritten digits (0–9).

## Generated Files

The following ARFF files are generated using `wekaDataset.ipynb`:

- `mnist_train.arff`: Contains 54,000 training instances.
- `mnist_test.arff`: Contains 10,000 testing instances.

Each instance contains:
- 784 numerical attributes representing pixel values.
- One nominal class attribute (`digit`) representing the actual digit (0–9).

## How to Generate the Files

1. Open `wekaDataset.ipynb`.
2. Run the notebook cells to load and preprocess the MNIST dataset.
3. Generate the ARFF files.
4. Use the generated files in Weka Explorer.

**Note:** The ARFF files are not included in this GitHub repository because of their large file sizes. They are provided separately for the project submission.
