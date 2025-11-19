🧠 CNN Image Classification – Rock, Paper, Scissors

This project implements a Convolutional Neural Network (CNN) to classify images of hand gestures representing Rock, Paper, and Scissors.
The model is built and trained using PyTorch, and it achieves a strong accuracy on the test dataset.

📌 Project Overview

The goal of this work is to develop and evaluate a CNN capable of learning visual patterns from images and predicting the correct class label.
The workflow includes:

Preprocessing the image dataset

Building a custom CNN architecture

Training the model

Evaluating performance

Analyzing results

🏗️ Model Architecture
🔹 Convolutional Block

Your model uses multiple Conv2D layers with:

Increasing filter sizes

Kernel size: 3×3

Padding to preserve spatial dimensions

ReLU activation

MaxPooling for downsampling

This helps the model learn low-level to high-level visual features.

🔹 Fully Connected Block

After flattening:

Dense Linear layers

ReLU activations

Dropout for regularization

Final softmax layer for 3-class classification (Rock/Paper/Scissors)

⚙️ Training Details

Optimizer: (e.g., Adam)

Loss Function: CrossEntropyLoss

Learning Rate: (From your notebook config)

Epochs: (From training cell)

Batch Size: (If applicable)

✅ Final Test Accuracy: 98.17%

The model performs extremely well, showing strong generalization across classes.

📊 Results

High accuracy (98.17%)

Clear separation of classes

Smooth training and validation curves (if plotted)

🔍 Challenges Faced

Some common issues during implementation might include:

Handling dataset paths and image loading

Debugging training loop or shape mismatches

Managing GPU/CPU runtime differences

(You can update this section with your own experience.)

🚀 Future Improvements

To improve performance further:

Add Data Augmentation

Use Batch Normalization

Add more layers or tune hyperparameters

Use Transfer Learning (ResNet, MobileNet, etc.)

📁 Repository Structure

Example folder layout:

📦 CNN-Image-Classification
├── 📄 README.md
├── 📓 CNN_image_classification.ipynb
├── 📄 PES2UG23CS158_Week14_Report.pdf


🙌 Author

Christananda B
PES University
SRN: PES2UG23CS158
