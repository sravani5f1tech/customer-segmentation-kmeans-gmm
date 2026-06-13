# Customer Segmentation using K-Means and Gaussian Mixture Models (GMM)

## Project Overview

This project performs customer segmentation using unsupervised machine learning techniques. The objective is to group customers based on their purchasing behavior and income patterns, helping businesses better understand different customer segments and design targeted marketing strategies.

## Dataset

The dataset contains customer demographic and purchasing information, including:

* Income
* Recency
* Wine Purchases
* Fruit Purchases
* Meat Product Purchases
* Fish Product Purchases
* Sweet Product Purchases
* Gold Product Purchases
* Web Purchases
* Catalog Purchases
* Store Purchases
* Web Visits

Dataset Size: 2240 customers

## Project Workflow

1. Data Loading and Exploration
2. Missing Value Handling
3. Feature Selection
4. Feature Scaling using StandardScaler
5. Optimal Cluster Selection using Elbow Method
6. Customer Segmentation using K-Means Clustering
7. Customer Segmentation using Gaussian Mixture Models (GMM)
8. Cluster Evaluation using Silhouette Score
9. PCA-based Cluster Visualization
10. Comparison of K-Means and GMM

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn

## Results

### K-Means Clustering

Silhouette Score: 0.2753

### Gaussian Mixture Model (GMM)

Silhouette Score: 0.1601

## Conclusion

K-Means achieved a higher silhouette score than GMM on this dataset, indicating better cluster separation and more clearly defined customer groups.

## Key Learning Outcomes

* Data preprocessing and feature engineering
* Feature scaling techniques
* Unsupervised learning with K-Means
* Probabilistic clustering with GMM
* Cluster evaluation using Silhouette Score
* Dimensionality reduction using PCA
* Visual interpretation of clusters



