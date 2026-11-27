# Rice Classification Using KNN

## 1. Project Overview

This project focuses on classifying different varieties of rice using Machine Learning techniques, particularly the K-Nearest Neighbors (KNN) algorithm.

The dataset contains rice grain characteristics, including morphological and visual features, which can be used for classification.

## 2. Problem Statement

Identifying rice varieties based on their physical and visual characteristics can be time-consuming when performed manually.

This project explores Machine Learning techniques to classify rice varieties based on their extracted features.

## 3. Project Objectives

- Understand and explore the rice dataset.
- Perform data analysis and visualization.
- Prepare features for Machine Learning.
- Apply feature scaling using StandardScaler.
- Implement the K-Nearest Neighbors algorithm.
- Evaluate classification performance.

## 4. Dataset Description

Dataset: Rice_MSC_Dataset.xlsx

The dataset contains 75,000 records and 106 feature columns, including the target column `CLASS`.

The features include:
- Morphological characteristics
- Shape-related measurements
- RGB colour features
- HSV colour features
- Lab colour features
- Other image-derived features

## 5. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 6. Machine Learning Algorithm

**K-Nearest Neighbors (KNN)**

KNN is a supervised Machine Learning algorithm used for classification. It predicts the class of a data point based on the nearest neighboring data points.

## 7. Feature Scaling

StandardScaler is imported to standardize numerical features before applying distance-based classification.

## 8. Project Files

- Rice Classification using KNN.ipynb – Jupyter Notebook.
- Rice_MSC_Dataset.xlsx – Rice classification dataset.
- requirements.txt – Python dependencies.
- README.md – Project documentation.

## 9. How to Run the Project

1. Clone the repository.
2. Install the dependencies using `pip install -r requirements.txt`.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.

## 10. Conclusion

This project explores the application of K-Nearest Neighbors for rice variety classification using numerical features extracted from rice grain images.

It provides practical experience in data analysis, feature scaling, and supervised Machine Learning.

---

**Developed as a Machine Learning project.**
