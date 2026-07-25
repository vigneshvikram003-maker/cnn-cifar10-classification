# CNN for CIFAR-10 Image Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/your-username/cnn-cifar10-classification/blob/main/CNN.ipynb)

This repository contains a Jupyter notebook that builds, trains, and evaluates a **Convolutional Neural Network (CNN)** for image classification on the **CIFAR-10** dataset using **TensorFlow/Keras**.

The notebook demonstrates key deep‑learning concepts, from manual convolution to model evaluation, making it ideal for beginners exploring computer vision.

## 📌 Overview

CIFAR‑10 consists of 60,000 color images (32×32 pixels) across 10 classes:
- Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck

A simple but effective CNN architecture is implemented using:
- Two convolutional layers with ReLU activation
- Max‑pooling layers for down‑sampling
- Dense layers for classification
- Softmax output for 10 classes

The model achieves **~69% test accuracy** on the unseen test set.

## ✨ Features

- **Manual convolution** – visualises Sobel edge detection.
- **CNN layer construction** – `Conv2D`, `MaxPooling2D`, `Flatten`, `Dense`.
- **Data preprocessing** – normalisation and one‑hot encoding.
- **Training** – 20 epochs with validation.
- **Performance evaluation** – learning curves (training vs. validation loss/accuracy) and a classification report (precision, recall, F1‑score).

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- TensorFlow 2.x
- Matplotlib
- Scikit‑learn
- Pandas (optional, for plotting)

### Installation & Usage
1. **Clone this repository**:
   ```bash
   git clone https://github.com/your-username/cnn-cifar10-classification.git
   cd cnn-cifar10-classification
