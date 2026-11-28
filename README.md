CIFAR-10 Image Classification using CNN and ANN

Project Overview:
This project focuses on building and comparing deep learning models for image classification using the CIFAR-10 dataset. It explores how Artificial Neural Networks (ANN) and Convolutional Neural Networks (CNN) perform when classifying images into multiple categories.
The primary objective was to understand the effectiveness of different neural network architectures in image recognition and improve classification performance using deep learning techniques.

Objectives:
Build an image classification system using deep learning.
Implement and compare ANN and CNN architectures.
Understand image preprocessing and model training.
Evaluate model performance using test data.
Explore the advantages of CNNs in extracting spatial features from images.

Dataset-
The project uses the CIFAR-10 dataset, which contains:
60,000 colour images,
10 different object categories,
50,000 training images,
10,000 testing images,
Image dimensions: 32 × 32 pixels,
Classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.
The dataset is loaded directly using TensorFlow/Keras, so no separate CSV dataset is required.

Technologies & Tools:
Programming Language: Python ;
Deep Learning Framework: TensorFlow / Keras ;
Libraries: NumPy, Matplotlib ;
Environment: Jupyter Notebook ;
Concepts: Artificial Neural Networks (ANN), Convolutional Neural Networks (CNN), Image Classification, Deep Learning

Methodology-
The project follows these major steps:
Dataset Loading: Load the CIFAR-10 dataset using TensorFlow/Keras.
Data Preprocessing: Prepare and normalize image data for model training.
ANN Implementation: Build a baseline Artificial Neural Network for image classification.
CNN Implementation: Develop a Convolutional Neural Network to learn spatial features from images.
Model Training: Train both models using the training dataset.
Model Evaluation: Evaluate performance on unseen test images and compare the results.

Results & Performance:
The models achieved the following accuracies:
ANN achieved 51.02% training accuracy and 47.77% test accuracy, while CNN achieved 93.08% training accuracy and 84.45% test accuracy, outperforming ANN by 36.68 percentage points in test accuracy.
This demonstrates the effectiveness of convolutional layers in learning spatial features and improving image classification performance.

Key Learnings:
Practical implementation of ANN and CNN architectures.
Understanding image preprocessing and normalization.
Working with TensorFlow and Keras.
Comparing deep learning model performance.
Understanding the role of convolution and feature extraction in computer vision.

How to Run the Project-
Clone this repository:
git clone https://github.com/YOUR-USERNAME/CIFAR10-Image-Classification-CNN-ANN.git
Navigate to the project directory:
cd CIFAR10-Image-Classification-CNN-ANN
Install the required libraries:
pip install tensorflow numpy matplotlib jupyter
Launch Jupyter Notebook:
jupyter notebook
Open the project notebook and run the cells sequentially.

Author : Anika Sharma
