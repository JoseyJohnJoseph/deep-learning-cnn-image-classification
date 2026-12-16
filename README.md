# deep-learning-cnn-image-classification
CNN-based image classification using TensorFlow and Keras on the Intel Image Classification dataset. Includes data preprocessing, augmentation, model training, evaluation, and prediction visualizations.
# CNN-Based Image Classification Using Deep Learning

## Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify natural scene images into six categories using the Intel Image Classification dataset.

The model learns visual features from images and predicts whether an image belongs to one of the following categories:

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Dataset

**Intel Image Classification Dataset**

The dataset contains natural scene images organized into six classes.

The training dataset was divided into:
- 80% training data (11,228 images)
- 20% validation data (2,806 images)

An independent test dataset containing 3,000 images was used for final evaluation.

All images were resized to 150 × 150 pixels.

## Model Architecture

The CNN architecture includes:

- Four convolutional layers with ReLU activation
- Four MaxPooling layers
- Global Average Pooling
- Fully connected Dense layer with 256 neurons
- Dropout regularization (0.5)
- Softmax output layer with six classes

Data augmentation techniques:
- Horizontal flipping
- Random rotation
- Random zoom
- Random translation

Pixel values were normalized using a Keras Rescaling layer.

## Model Training

- Optimizer: Adam
- Learning rate: 0.001
- Loss function: Sparse Categorical Crossentropy
- Batch size: 32
- Maximum epochs: 20
- Early stopping and model checkpointing

## Results

| Metric | Result |
|---|---:|
| Training Accuracy | 83.99% |
| Validation Accuracy | 83.25% |
| Test Accuracy | 83.33% |
| Test Loss | 0.4497 |
| Macro F1-score | 83.56% |

### Class-wise F1-score

| Class | F1-score |
|---|---:|
| Buildings | 80.79% |
| Forest | 96.90% |
| Glacier | 75.00% |
| Mountain | 76.87% |
| Sea | 84.56% |
| Street | 87.24% |



## Project Files

- `DL_Assignment_1_CNN.ipynb` – Complete CNN implementation, training, evaluation, and visualizations.
- `DL_Assignment1_CNN_Model.keras` – Saved trained CNN model.
- `requirements.txt` – Python dependencies required to run the project.
- `training_accuracy_loss.png` – Training and validation performance plots.
- `confusion_matrix.png` – Confusion matrix for test-set evaluation.
- `prediction_samples.png` – Sample image predictions with confidence scores.

## Visual Results

### Training and Validation Accuracy/Loss
![Training Accuracy and Loss](training_accuracy_loss.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### Sample Predictions
![Prediction Samples](prediction_samples.png)


## How to Run

1. Open the notebook using Google Colab.
2. Download the Intel Image Classification dataset from Kaggle.
3. Configure your Kaggle API credentials securely in Colab.
4. Run the notebook cells sequentially.
5. Train and evaluate the CNN model.

## Acknowledgements

Dataset: Intel Image Classification – Kaggle.

This project was developed as part of a Deep Learning assignment to explore CNN-based image classification.

## Author

Josey John Joseph

GitHub: https://github.com/JoseyJohnJoseph
