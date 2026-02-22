# Brain Tumor Classification Using CNN

## Project Overview

This project implements a Deep Learning-based Brain Tumor Classification system using MRI scan images.

The objective is to classify MRI brain images into:
- Tumor Present (Yes)
- No Tumor (No)

The model uses a Convolutional Neural Network (CNN) for binary image classification.

---

# Dataset Structure

The dataset is organized as:

image/
 ├── yes/   → MRI images with tumor  
 └── no/    → MRI images without tumor  

Total dataset size: ~22 MB  
Total images: 237  

#Model Architecture

The model is built using TensorFlow/Keras.

Architecture includes:
- Convolutional Layers
- ReLU Activation
- MaxPooling Layers
- Flatten Layer
- Fully Connected Dense Layers
- Output Layer (Sigmoid Activation)

Training configuration:
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Metric: Accuracy

---

# Model Performance

The CNN model achieved strong performance on unseen MRI data.

| Dataset      | Loss    | Accuracy |
|-------------|---------|----------|
| Validation  | 0.2384  | 89.57%   |
| Testing     | 0.2737  | 86.77%   |

The small gap between validation and testing accuracy indicates good generalization and limited overfitting.


