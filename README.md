# Brain Cancer Classification Using CNN

## Project Description

This project implements a Convolutional Neural Network (CNN) for multi-class classification of brain tumors using MRI images.

The model is designed to automatically detect and classify brain tumors into four categories:
- Glioma
- Meningioma
- Pituitary
- No Tumor

## Objective

The objective of this project is to build a deep learning model capable of accurately classifying brain MRI images and demonstrating strong generalization performance with minimal overfitting.

## Dataset

The dataset consists of brain MRI images organized into four categories:

- Glioma
- Meningioma
- Pituitary
- No Tumor

Images are loaded using:

tf.keras.preprocessing.image_dataset_from_directory

## Data Preprocessing

The following preprocessing steps were applied:

- Image resizing to 150x150 pixels
- Conversion to grayscale
- Normalization of pixel values
- One-hot encoding of labels
- Train-validation split (80% training, 20% validation)

## Data Augmentation

To improve model generalization, the following augmentation techniques were used:

- Random horizontal flip
- Random rotation
- Random zoom
- Random contrast

## Model Architecture

The CNN model includes:

- Convolutional layers
- MaxPooling layers
- Dropout layers
- Fully connected layers
- Softmax output layer

Input shape:

150 x 150 x 1

## Training

- Epochs: 40
- Batch size: 32
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Callback: ModelCheckpoint

## Evaluation

The model performance was evaluated using:

- Accuracy
- Loss
- Classification Report
- Confusion Matrix

## Results

The model achieved strong performance in classifying brain tumors with stable validation accuracy and minimal overfitting.

Training and validation curves show good convergence behavior.

## How to Run

Install dependencies:

pip install -r requirements.txt

Run the notebook:

jupyter notebook Brain_cancer_classification.ipynb

## Project Structure

project/

Brain_cancer_classification.ipynb  
README.md  
requirements.txt  
dataset/

## Future Improvements

- Hyperparameter tuning
- Transfer learning (ResNet / EfficientNet)
- Model deployment using FastAPI
- Integration into hospital diagnostic systems

## Author

Mohamed Gaber  
AI Engineer | Machine Learning | Computer Vision
