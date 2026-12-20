# Mall Customer Segmentation 📊

## Project Overview

This project focuses on segmenting mall customers into different groups using the K-Means Clustering algorithm.

The goal is to understand customer behavior based on their annual income and spending scores and identify different customer segments.

## Dataset Description

The Mall Customers dataset contains 200 customer records and 5 features:

- CustomerID
- Genre
- Age
- Annual Income (k$)
- Spending Score (1-100)

**Dataset Information:**
- Total Records: 200
- Total Features: 5
- Missing Values: None
- Duplicate Records: Checked during data cleaning

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data Loading
2. Data Exploration
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Feature Scaling using StandardScaler
7. Finding Optimal Clusters using the Elbow Method
8. Customer Segmentation using K-Means
9. Cluster Visualization using PCA

## Machine Learning Algorithm

**K-Means Clustering**

The model uses two features:
- Annual Income (k$)
- Spending Score (1-100)

StandardScaler was applied to scale the selected features before clustering.

The Elbow Method was used to determine the optimal number of clusters. Based on the analysis, 5 clusters were selected.

## 📈 Results and Findings

The K-Means Clustering algorithm successfully divided 200 mall customers into five different segments.

### Cluster Summary

| Cluster | Customers | Avg. Age | Avg. Income | Avg. Spending |
|---|---:|---:|---:|---:|
| 0 | 81 | 42.72 | 55.30 | 49.52 |
| 1 | 39 | 32.69 | 86.54 | 82.13 |
| 2 | 22 | 25.27 | 25.73 | 79.36 |
| 3 | 35 | 41.11 | 88.20 | 17.11 |
| 4 | 23 | 45.22 | 26.30 | 20.91 |

### Customer Segment Interpretation

- **Cluster 0:** Average income and average spending customers.
- **Cluster 1:** High income and high spending customers.
- **Cluster 2:** Low income and high spending customers.
- **Cluster 3:** High income and low spending customers.
- **Cluster 4:** Low income and low spending customers.

### PCA Visualization

Principal Component Analysis (PCA) was used to visualize the customer clusters in two dimensions.

The explained variance of the principal components was:

- PC1: 50.50%
- PC2: 49.50%
- Total Explained Variance: 100%

## 📊 Visualizations

## 📊 Visualizations

### 1. Elbow Method
![Elbow Method](images/Elbow%20Method.png)

### 2. Customer Segmentation
![Customer Segmentation](images/Customer%20Segmentation.png)

### 3. Customer Clusters using PCA
![PCA Visualization](images/Customer%20Cluster%20using%20PCA.png)

### 4. Correlation Heatmap
![Correlation Heatmap](images/Corelation%20Heatmap.png)

### 5. Age vs Spending Score
![Age vs Spending Score](images/Age%20vs%20Spending%20Score.png)

### 6. Annual Income vs Spending Score
![Annual Income vs Spending Score](images/Annual%20income%20vs%20Spending%20Score.png)

## Conclusion

This project demonstrates how unsupervised machine learning can be used to identify customer segments based on income and spending behavior.

The analysis identified five distinct customer groups, providing useful insights into different customer spending patterns.

These insights can help businesses understand their customers and develop more targeted marketing strategies.

## Author

**Minahil**
