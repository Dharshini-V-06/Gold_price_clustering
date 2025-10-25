# Gold Price Clustering Analysis

## Project Overview

This project performs **unsupervised clustering analysis** on historical gold price data to identify patterns and trends over time. Three clustering algorithms were applied: **K-Means**, **DBSCAN**, and **Hierarchical Clustering**. Data preprocessing, feature engineering, and dimensionality reduction were applied to improve clustering performance.

---

Dataset link: [Gold price dataset](https://www.kaggle.com/datasets/faisaljanjua0555/daily-gold-price-historical-dataset)

## Dataset

* **File:** `gold.csv`
* **Shape:** (5703, 7)
* **Columns:**

  * `Date`: Date of observation
  * `Open`: Opening price
  * `High`: Highest price
  * `Low`: Lowest price
  * `Close`: Closing price
  * `Volume`: Trading volume
  * `Currency`: Currency used (USD for all rows)

---

## Data Preprocessing

1. Converted `Date` to datetime format.
2. Extracted additional features: `Year`, `Month`, `Day`.
3. Dropped `Date` and `Currency` columns (not informative for clustering).
4. Checked for missing or duplicate values → none found.
5. Skewness check:

   * Only `Volume` had high skew (1.23).
6. Applied **PowerTransformer (Yeo-Johnson)** on `Volume` to reduce skewness.
7. Clipped extreme outliers in `Volume` using 1st and 99th percentile.
8. Standardized all numeric features using **StandardScaler**.

---

## Exploratory Data Analysis

* Boxplots were generated for all numeric features to check distribution and outliers.
* Skewness reduced after PowerTransform and outlier clipping.

---

## Dimensionality Reduction

* Applied **PCA** to reduce dimensions to 2 components for visualization purposes.

---

## Clustering Algorithms

### 1. K-Means Clustering

* Tested clusters from 1 to 10 using **Elbow Method**.
* Calculated **Silhouette Scores**:

  ```
  k=2: 0.637
  k=3: 0.564
  k=4: 0.525
  ...
  ```
* Best K-Means clustering: **2 clusters**.
* Cluster counts:

  ```
  Cluster 0: 2281
  Cluster 1: 3422
  ```
* Silhouette score: **0.6370** → good separation.

---

### 2. DBSCAN

* Tested using nearest neighbor distance plot for tuning `eps`.
* Parameters used: `eps=0.2`, `min_samples=3`.
* Results:

  * Silhouette score: **-0.2663** → poor clustering.
  * Cluster counts:

    ```
    0: 5671
    -1 (noise): 26
    1,2: 3 each
    ```
* **Conclusion:** DBSCAN not suitable for this dataset due to uneven densities.

---

### 3. Hierarchical Clustering

* Tested different linkages: `ward`, `complete`, `average`, `single`.
* Best performance:

  * Linkage: **average**
  * Number of clusters: **2**
  * Silhouette score: **0.6294**
* Cluster counts:

  ```
  Cluster 0: 1896
  Cluster 1: 3807
  ```
* **Conclusion:** Hierarchical clustering is consistent with K-Means.

---

## Observations

* Both K-Means and Hierarchical clustering favor **2 clusters** with high silhouette scores (~0.63).
* DBSCAN performed poorly due to most points being grouped in a single cluster and many small clusters/noise.
* Adding `Year`, `Month`, `Day` as features helps clustering capture temporal trends in gold prices.

---

## How to Use

1. Load dataset (`gold.csv`).
2. Preprocess data:

   * Convert `Date` to datetime.
   * Extract `Year`, `Month`, `Day`.
   * Scale numeric features.
   * Handle skewness/outliers in `Volume`.
3. Apply clustering algorithms:

   * **K-Means** for general patterns.
   * **Hierarchical clustering** for dendrogram analysis.
4. Evaluate using **silhouette score** to choose the optimal cluster count.
5. Visualize clusters using PCA or feature pair plots.

---

## Libraries Used

* `pandas`, `numpy` → data manipulation
* `matplotlib`, `seaborn` → visualization
* `sklearn.preprocessing` → StandardScaler, PowerTransformer
* `sklearn.decomposition` → PCA
* `sklearn.cluster` → KMeans, DBSCAN, AgglomerativeClustering
* `sklearn.metrics` → silhouette_score
* `sklearn.neighbors` → NearestNeighbors

---

## Conclusion

* **Optimal clusters:** 2
* **Best clustering method:** K-Means or Hierarchical (average linkage)
* **Silhouette score:** ~0.63
* DBSCAN is not recommended for this dataset.
* Clustering can help detect trends and periods of similar gold price behaviors for further analysis.

---

