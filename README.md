# Handwritten Digit Recognition using ANN

This project implements a Handwritten Digit Recognition system using an Artificial Neural Network (ANN) trained on the MNIST dataset.

## Problem Statement
- Perform data analysis on handwritten digit images
- Classify handwritten digits (0–9)
- Compare different classification models and identify the best one

## Dataset
- Dataset: MNIST
- Image size: 28 × 28 pixels
- Pixel values: 0–255 (grayscale)
- Total classes: 10 (digits 0–9)

## Approach
- Images are normalized and flattened into 1D vectors
- A fully connected neural network is trained
- The model predicts digits from unseen test images

## Model Architecture
- Input layer: 784 neurons
- Hidden layer 1: 128 neurons (ReLU)
- Hidden layer 2: 64 neurons (ReLU)
- Output layer: 10 neurons (Softmax)

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

## How to Run
1. Open the notebook in Google Colab
2. Run all cells sequentially
3. View predictions and accuracy results

## Results
- The ANN model achieves high accuracy on test data
- Successfully classifies handwritten digits

## Future Enhancements
- Implement CNN for improved accuracy
- Add a graphical user interface for user input

---

**Author:** Mohammed Rashil
