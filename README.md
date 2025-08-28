# Brain Tumor Detection System
# Project OverView:
Brain tumors are one of the most life-threatening diseases, and early diagnosis plays a crucial role in effective treatment. Manual tumor detection from MRI scans is time-consuming and prone to human error. To address this, we developed an automated Brain Tumor Detection System using Convolutional Neural Networks (CNNs).

This system classifies MRI brain images into four categories:

Glioma

Meningioma

Pituitary Tumor

No Tumor

The model is deployed as a Flask web application, where users can upload MRI images and instantly receive predictions with confidence scores.


# Methodology
1. # Dataset:
   Publicly available dataset (e.g., Kaggle Brain MRI Dataset).

   Contains labeled MRI images across four classes.

   Data preprocessing: resizing images (128x128), normalization, train-test split.

2. # Model Architecture
   Input Layer: MRI image (128×128×3).

   Convolutional Layers: Extract spatial features.

   Pooling Layers: Reduce dimensionality.

   Dropout Layers: Prevent overfitting.

   Dense Layers: Fully connected for classification.

   Output Layer: Softmax activation → 4 classes.

3. # Training
   Optimizer: Adam

   Loss Function: Categorical Cross-Entropy

   Epochs: 20–50 (tuned experimentally)

   Batch Size: 32

   Evaluation Metrics: Accuracy, Precision, Recall, F1-score

4. # Deployment
   Backend: Flask (Python)

   Frontend: HTML, CSS (upload form + results page)

   User uploads an MRI scan → Model predicts tumor type → Result displayed with confidence.

5. # Results
   Achieved ~95% accuracy on the test dataset.

   Model correctly classifies MRI scans into tumor/no tumor categories.

  It Provides confidence scores to help doctors make informed decisions.



   




   



