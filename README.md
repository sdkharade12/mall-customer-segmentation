# Customer Segmentation using K-Means Clustering

## Project Overview

This project explores **customer segmentation using unsupervised machine learning**. The goal is to group customers based on their **annual income and spending behavior** to identify different customer segments.

Customer segmentation helps businesses understand purchasing patterns and design **targeted marketing strategies**.

The clustering is implemented using **K-Means**, and the optimal number of clusters is determined using the **Elbow Method**.

---

# Dataset

The dataset contains information about mall customers.

### Features

| Feature        | Description                               |
| -------------- | ----------------------------------------- |
| CustomerID     | Unique identifier for each customer       |
| Gender         | Gender of the customer                    |
| Age            | Age of the customer                       |
| Annual Income  | Annual income of the customer (in k$)     |
| Spending Score | Score assigned based on spending behavior |

For clustering, the following features were used:

* **Annual Income**
* **Spending Score**

CustomerID was excluded because it does not contribute to clustering patterns.

---

# Project Workflow

The project follows a standard **unsupervised learning pipeline**:

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Feature Selection
4. Feature Scaling
5. Determining Optimal Clusters (Elbow Method)
6. Applying K-Means Clustering
7. Cluster Visualization
8. Cluster Analysis
9. Customer Profiling
10. Business Insights

---

# Exploratory Data Analysis

EDA was performed to understand the distribution of variables and relationships between features.

Key visualizations included:

* Age distribution
* Annual income distribution
* Spending score distribution
* Scatter plots showing feature relationships

These visualizations helped reveal **potential clustering patterns** in the dataset.

---

# Feature Scaling

Since **K-Means is a distance-based algorithm**, feature scaling was applied to ensure all features contribute equally during clustering.

Standardization was performed before training the model.

---

# Determining Optimal Number of Clusters

The **Elbow Method** was used to determine the optimal number of clusters.

This method calculates **Within Cluster Sum of Squares (WCSS)** for different values of K.

The elbow point in the graph indicated that:

**Optimal K = 5 clusters**

---

# K-Means Clustering

K-Means clustering was applied using the selected features:

* Annual Income
* Spending Score

Each customer was assigned a **cluster label**, representing a specific customer segment.

---

# Cluster Visualization

Clusters were visualized using a scatter plot:

* X-axis → Annual Income
* Y-axis → Spending Score
* Colors → Cluster labels

This visualization clearly shows **five distinct customer groups**.

---

# Customer Segments (Insights)

The clustering results revealed the following customer segments:

| Cluster Type                        | Interpretation              |
| ----------------------------------- | --------------------------- |
| High Income – High Spending         | Premium customers           |
| High Income – Low Spending          | Potential marketing targets |
| Low Income – High Spending          | Impulsive / young shoppers  |
| Low Income – Low Spending           | Low engagement customers    |
| Moderate Income – Moderate Spending | Average customers           |

These segments can help businesses design **targeted marketing strategies**.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

# Key Concepts Used

* Unsupervised Learning
* K-Means Clustering
* Elbow Method
* Feature Scaling
* Cluster Profiling

---

# Conclusion

This project demonstrates how **K-Means clustering can be used to identify meaningful customer segments based on spending behavior**.

The discovered clusters provide insights that can help businesses:

* understand customer groups
* personalize marketing strategies
* improve customer engagement

---

# Future Improvements

Possible extensions of this project include:

* Evaluating clusters using **Silhouette Score**
* Applying **Hierarchical Clustering**
* Building **3D cluster visualizations**
* Using additional customer behavioral features

