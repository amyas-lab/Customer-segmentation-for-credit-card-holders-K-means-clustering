# Customer Segmentation for Credit Card Holders

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C6A8D?style=for-the-badge)

A professional Machine Learning project applying K-Means Clustering and Principal Component Analysis (PCA) to segment credit card customers based on their financial behaviors.

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Details](#dataset-details)
- [Methodology](#methodology)
  - [Data Preprocessing](#data-preprocessing)
  - [Dimensionality Reduction (PCA)](#dimensionality-reduction-pca)
  - [K-Means Clustering](#k-means-clustering)
- [Setup & Installation](#setup--installation)

## 📌 Project Overview
This project aims to develop a customer segmentation model to understand the usage behavior of approximately 9,000 active credit card holders over the last 6 months. By grouping customers into distinct clusters, financial institutions can tailor marketing strategies, optimize credit limits, and deeply analyze purchasing behaviors. 

## 📊 Dataset Details
The dataset operates at a customer level with **18 behavioral variables**, including:
*   **Balance & Purchases**: `BALANCE`, `PURCHASES`, `ONEOFF_PURCHASES`, `INSTALLMENTS_PURCHASES`
*   **Frequencies**: `BALANCE_FREQUENCY`, `PURCHASES_FREQUENCY`, `CASH_ADVANCE_FREQUENCY`
*   **Credit & Payments**: `CREDIT_LIMIT`, `PAYMENTS`, `MINIMUM_PAYMENTS`, `PRC_FULL_PAYMENT`
*   **Tenure**: Duration of credit card service (`TENURE`).

## 🧠 Methodology

### Data Preprocessing
- **Missing Value Handling**: Minimal missing values imputed robustly based on feature distributions.
- **Scaling and Normalization**: Applied techniques such as `StandardScaler` / `MinMaxScaler` / `RobustScaler` / `MaxAbsScaler` to standardize feature variances ensuring no single dynamic variable heavily biases the distance metric for K-Means.

### Dimensionality Reduction (PCA)
To mitigate the "curse of dimensionality" and better visualize the dataset:
- Principal Component Analysis (PCA) was employed. 
- The optimal number of principal components was heavily tested to cover the maximum possible variance of the original higher-dimensional space (e.g. 2 to 3 components to retain up to ~82% of the variance).

### K-Means Clustering
- **Optimal _k_ Selection**: Standard metric approaches like the **Elbow Method** (using Yellowbrick's `KElbowVisualizer`) and the **Silhouette Score** were strategically used to decide the final number of clusters perfectly tailored for business interpretation.
- **Cluster Diagnostics**: Post-modeling evaluations explicitly mapped out traits per cluster—differentiating traits between high-purchasing "revolvers," heavy cash-advance users, and inactive holders.

## ⚙️ Setup & Installation

1. **Clone the repository** (if applicable) or download the specific folder:
   ```bash
   git clone <repository_url>
   cd Customer-segmentation-for-credit-card-holders-K-means-clustering
   ```

2. **Install all dependencies:**
   Make sure you have an active Python environment, then install the required packages.
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook:**
   Load the Jupyter server to dive deep into the comprehensive analysis, code blocks, and feature evaluations.
   ```bash
   jupyter notebook Customer_Segmentation_KMeans.ipynb
   ```
