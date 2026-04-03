# MSCS 634 – Lab 5: Clustering using Hierarchical and DBSCAN Techniques

## Overview

This lab explores clustering techniques using Hierarchical Clustering and DBSCAN on the Wine dataset from the sklearn library. The objective is to understand how different clustering algorithms group data based on similarity, evaluate their performance, and interpret the results using visualization and metrics.

---

## Dataset

The Wine dataset contains chemical analysis of wines with 13 numerical features such as alcohol content, acidity, color intensity, and phenols. It is widely used for clustering and classification tasks.

- Number of samples: 178  
- Number of features: 13  
- No missing values  

---

## Methodology

### Data Preparation
- Loaded dataset using sklearn
- Converted data into a pandas DataFrame
- Standardized features using StandardScaler to ensure equal contribution

---

### Hierarchical Clustering
- Applied Agglomerative Clustering with different values of `n_clusters`
- Visualized clusters using scatter plots (Alcohol vs Color Intensity)
- Generated a dendrogram to analyze hierarchical structure

**Result:**
- Successfully identified meaningful clusters
- Clear separation observed in visualizations
- Dendrogram suggested optimal clustering around 3 groups

---

### DBSCAN Clustering
- Applied DBSCAN with parameters `eps=0.8`, `min_samples=5`
- Evaluated clustering performance using:
  - Silhouette Score
  - Homogeneity Score
  - Completeness Score

**Initial Result:**
- All data points classified as noise (-1)
- Silhouette Score = -1  
- Homogeneity Score = 0.0  
- Completeness Score = 1.0  

---

### Parameter Tuning
- Increased `eps` to 1.5 to improve clustering

**Result:**
- DBSCAN still failed to form meaningful clusters
- Indicates lack of strong density-based structure in the dataset

---

## Key Insights

- Hierarchical Clustering performed well and successfully captured natural groupings in the dataset.
- DBSCAN struggled due to the absence of dense clusters and sensitivity to parameter selection.
- The dataset is better suited for distance-based clustering rather than density-based methods.
- Proper parameter tuning is critical, especially for DBSCAN.

---

## Challenges

- Selecting appropriate parameters for DBSCAN (`eps`, `min_samples`)
- Interpreting clustering failure and understanding its cause
- Comparing different clustering approaches effectively

---

## Conclusion

This lab demonstrates that clustering performance depends heavily on the nature of the dataset and algorithm choice. While Hierarchical Clustering effectively identified meaningful groups, DBSCAN was not suitable for this dataset due to its reliance on density-based clustering.

Understanding algorithm strengths and limitations is essential for selecting the right technique in real-world applications.
