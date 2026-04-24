# Melanoma_Detection_XAI_System
# Melanoma Detection System with Explainable AI (XAI)

## Overview
This project presents a deep learning-based system for melanoma skin cancer detection using dermoscopic images. The system integrates Explainable AI (XAI) techniques to provide interpretable predictions, improving trust and usability in clinical settings.

## Key Features
- Automated melanoma detection using DenseNet201
- Explainable AI integration using Grad-CAM and LIME
- Web-based interface for image upload and prediction
- Real-time prediction with visual explanations

## Tech Stack
- Backend: Python, Flask
- Frontend: React.js
- ML/DL: TensorFlow, Keras, OpenCV, Scikit-learn
- XAI: Grad-CAM, LIME

## System Architecture
- User uploads image via web interface
- Backend processes image and runs model inference
- Model predicts benign/malignant
- XAI generates heatmaps for interpretability
- Results displayed to user

## Model Details
- Architecture: DenseNet201 (Transfer Learning)
- Dataset: ~13,900 dermoscopic images
- Image Size: 224x224
- Techniques:
  - Data Augmentation (rotation, zoom, flipping)
  - Normalization
  - Dropout Regularization

## Performance
- Accuracy: ~87–88%
- ROC-AUC: 0.87
- Balanced training and testing performance (minimal overfitting)

## How to Run
1. Clone the repository
2. Install dependencies:
