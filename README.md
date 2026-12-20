# Face Mask Classification Using CNN

## Project Overview
This project implements a Convolutional Neural Network (CNN) to classify images into two categories: With Mask and Without Mask.

The model processes facial images, extracts visual features, and predicts whether a person is wearing a face mask.

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- Jupyter Notebook

## Project Workflow
1. Dataset Loading
2. Image Preprocessing
3. Image Resizing to 150 × 150 pixels
4. Label Encoding
5. Conversion of Images into NumPy Arrays
6. CNN Model Architecture Design
7. Model Compilation
8. Model Training
9. Model Evaluation
10. Image Classification and Prediction

## Deep Learning Model
Convolutional Neural Network (CNN)

### Model Architecture
- Convolutional Layer: 32 filters
- Max Pooling Layer
- Flatten Layer
- Dense Layer: 100 neurons
- Dense Layer: 50 neurons
- Output Layer: 2 neurons

## Model Configuration
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Activation Functions: ReLU and Softmax
- Epochs: 100
- Batch Size: 100

## Classification Categories
- With Mask
- Without Mask

## Learning Outcomes
- Understanding Convolutional Neural Networks.
- Image preprocessing and resizing.
- Building CNN architectures using TensorFlow and Keras.
- Training image classification models.
- Evaluating deep learning models.
- Making predictions on unseen images.
