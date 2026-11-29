# KNN Image Classification Using MNIST Handwritten Digit Dataset

## 1. Project Overview

This project implements a **K-Nearest Neighbors (KNN)** machine learning algorithm to classify handwritten digits from the MNIST dataset.

The model identifies handwritten digits from images and classifies them into one of ten categories (0–9).

## 2. Objectives

- Understand and implement the K-Nearest Neighbors algorithm.
- Perform handwritten digit classification using the MNIST dataset.
- Apply data preprocessing and normalization.
- Evaluate the model using standard classification metrics.
- Understand the performance of KNN on image classification tasks.

## 3. Dataset Description

The project uses the **MNIST Handwritten Digit Dataset**.

Dataset details:

- Total images: 70,000
- Image dimensions: 28 × 28 pixels
- Features per image: 784
- Number of classes: 10 (digits 0–9)
- Image type: Grayscale handwritten digit images

The project uses a subset of the dataset consisting of 10,000 training images and 2,000 testing images.

## 4. Algorithm Used

**K-Nearest Neighbors (KNN)** is a supervised machine learning algorithm used for classification.

In this project, the value of K is set to **3**.

The algorithm classifies a new data point based on the majority class among its three nearest neighbors.

Euclidean distance is used to calculate the distance between data points.

## 5. Technologies Used

- Python
- Google Colab
- NumPy
- Matplotlib
- Scikit-learn
- MNIST Dataset

## 6. Data Preprocessing

The following preprocessing steps are performed:

1. Load the MNIST dataset.
2. Convert image data into numerical feature vectors.
3. Flatten each 28 × 28 image into 784 features.
4. Normalize pixel values from the range 0–255 to 0–1.
5. Select training and testing subsets.

## 7. Implementation

The project is implemented using Python in Google Colab.

Main implementation steps:

1. Import the required libraries.
2. Load the MNIST dataset using `fetch_openml()`.
3. Preprocess and normalize the image data.
4. Split the dataset into training and testing subsets.
5. Initialize the KNN classifier with K = 3.
6. Train the model.
7. Predict handwritten digits from the testing dataset.
8. Evaluate the model's performance.

## 8. Model Evaluation

The performance of the KNN classifier is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

These evaluation metrics help measure the classification performance of the model.

## 9. Project Structure

```text
KNN-ML-IMAGECLASSIFICATION/
│
├── notebooks/
│   └── KNN_Image_Classification.ipynb
│
├── ML Assignment.pdf
├── Project Report.pdf
└── README.md
```

## 10. Installation and Usage

### Install Required Libraries

```bash
pip install numpy matplotlib scikit-learn
```

### Run the Project

1. Open the notebook from the `notebooks` folder.
2. Open it using Google Colab or Jupyter Notebook.
3. Run the cells sequentially.
4. Observe the model predictions and evaluation results.

## 11. Project Documents

- [ML Assignment](ML%20Assignment.pdf)
- [Project Report](Project%20Report.pdf)
- [Python Notebook](notebooks/KNN_Image_Classification.ipynb)

## 12. Conclusion

This project demonstrates the application of the K-Nearest Neighbors algorithm for handwritten digit classification using the MNIST dataset.

Through this project, we understand how image data can be preprocessed, classified, and evaluated using a supervised machine learning algorithm.

The project also provides practical experience with Python, Scikit-learn, and machine learning model evaluation.

---

**Project Topic:** KNN Classification Using MNIST Handwritten Digit Dataset  
**Algorithm:** K-Nearest Neighbors (KNN)  
**K Value:** 3
