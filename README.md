# Handwritten-Digit-Clustering-DBSCAN-PCA-

An unsupervised machine learning project to cluster handwritten digits from the MNIST dataset using Principal Component Analysis (PCA) for dimensionality reduction and DBSCAN for clustering.

📋 Table of Contents
Overview

Dataset

Methodology

Principal Component Analysis (PCA)

DBSCAN Clustering

Results and Evaluation

Visualizations

Tools and Technologies

How to Run This Project

📖 Overview
This project explores the power of unsupervised learning to identify and group handwritten digits without any prior knowledge of their actual labels. Unlike classification, where a model is trained on labeled data, this project uses clustering to discover the natural groupings within the data itself.

We first simplify the high-dimensional image data using PCA and then apply the DBSCAN (Density-Based Spatial Clustering of Applications with Noise) algorithm to identify clusters of digits and potential outliers.

💾 Dataset
Name: MNIST Dataset

Source: The dataset was loaded via the tensorflow.keras.datasets library, which is a reliable and standard source.

Content: It consists of 70,000 grayscale images of handwritten digits (0 through 9). Each image is 28x28 pixels.

Preparation: For this analysis, each 28x28 image was flattened into a 784-dimensional vector.

🔬 Methodology
Our approach involves a two-step process: dimensionality reduction followed by density-based clustering.

Principal Component Analysis (PCA)
A 784-dimensional vector for each image is computationally intensive and can suffer from the "curse of dimensionality." PCA is a technique used to reduce the number of features (dimensions) while preserving the most important information (variance) in the data. In this project, we reduced the 784 dimensions down to just 50 principal components, making the clustering step much more efficient.

DBSCAN Clustering
DBSCAN is a powerful clustering algorithm that groups together points that are closely packed, marking as outliers points that lie alone in low-density regions. Unlike K-Means, DBSCAN has two key advantages:

It does not require the number of clusters to be specified beforehand.

It can find arbitrarily shaped clusters and identify noise points.

This makes it an interesting alternative to K-Means for discovering the structure of the data organically.

📊 Results and Evaluation
The model was evaluated by mapping the clusters identified by DBSCAN to the true digit labels.

Accuracy: The final model achieved an accuracy of 84.09%. This is a strong result for a fully unsupervised task, demonstrating that the combination of PCA and clustering successfully identified the underlying structure of the digit data.

Confusion Matrix: The confusion matrix provides a detailed breakdown of the model's performance, showing which digits were easily separated and which were sometimes confused (e.g., '4' and '9').

📈 Visualizations
The primary visualization for this project is the Confusion Matrix, which compares the actual digit labels against the labels predicted by our clustering model.

The strong diagonal line indicates a high number of correct predictions for each digit class.

🛠️ Tools and Technologies
Python: The core programming language for the analysis.

Jupyter Notebook: The environment for writing and executing the code.

Key Libraries:

TensorFlow/Keras: For loading the MNIST dataset.

Scikit-learn: For StandardScaler, PCA, KMeans (or DBSCAN), and all evaluation metrics (accuracy_score, confusion_matrix).

Pandas: For data manipulation (though used minimally here).

Matplotlib & Seaborn: For generating the confusion matrix visualization.
