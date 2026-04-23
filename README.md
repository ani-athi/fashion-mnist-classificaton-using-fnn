# 🧠 Fashion MNIST Classification using Feedforward Neural Network (FNN)

This project demonstrates the application of a Feedforward Neural Network (FNN) on the Fashion MNIST dataset for image classification.

Unlike Convolutional Neural Networks (CNNs), this project explores how a fully connected neural network performs on image data.

---

## 🚀 Project Overview

Fashion MNIST is a dataset of grayscale images representing different types of clothing items.

In this project, we:
- Use a Feedforward Neural Network (FNN)  
- Flatten image data into vectors  
- Train a dense neural network for classification  
- Evaluate model performance  

---

## 📊 Dataset: Fashion MNIST

- 70,000 grayscale images (28×28 pixels)  
- 10 classes (T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot)  
- Each image is converted into a 784-dimensional vector  

---

## 🧩 Key Concepts Covered

- Image flattening for neural networks  
- Fully connected (dense) layers  
- Activation functions (ReLU, Softmax)  
- Forward propagation  
- Loss function and optimization  

---

## ⚙️ Model Workflow

1. Load and preprocess dataset  
2. Normalize pixel values  
3. Flatten images into vectors  
4. Build FNN model  
5. Train the model  
6. Evaluate performance  

---

## 📉 Results & Insights

- The FNN model successfully classifies Fashion MNIST images  
- However, performance is limited compared to CNNs  
- Key observation:
  - FNN ignores spatial structure of images  
  - CNNs are better suited for image tasks  

---

## 🛠️ Tech Stack

- Python  
- NumPy  
- Matplotlib  
- TensorFlow / Keras  

---

## 📁 Project Structure

├── fnn_fashion_mnist.ipynb
└── README.md

---

## 📌 Future Improvements

- Implement CNN for comparison  
- Improve architecture (more layers, dropout)  
- Hyperparameter tuning  
- Visualize misclassified images  

---

## 🎯 Motivation

This project helps understand the limitations of Feedforward Neural Networks when applied to image data and highlights why Convolutional Neural Networks are more effective.

---

## ⭐ Highlights

- Application of FNN on image dataset  
- Clear demonstration of model limitations  
- Strong foundation for CNN-based improvements  
