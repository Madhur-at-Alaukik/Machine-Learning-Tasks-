# Machine Learning – Daily Task Update
## Day 26: K-Means and Cluster Evaluation

Clustering groups records using similarities in their features, without a target label. K-Means is a common starting point for customer segmentation, but its groups must be checked for usefulness rather than accepted automatically.

### 1. How K-Means Works

K-Means chooses k centroids, assigns each observation to its nearest centroid, then recomputes each centroid as the mean of its assigned points. It repeats assignment and update until the groups stop changing much.

The objective, called **inertia**, is the sum of squared distances from observations to their assigned centroid. It always tends to decrease as k grows, so the lowest inertia alone does not select a useful number of clusters.

### 2. Select and Evaluate a Cluster Count

The **elbow method** plots inertia for different k values and looks for a point where additional clusters reduce inertia less sharply. The **silhouette score** compares how close each observation is to its own cluster versus the nearest other cluster. Higher scores indicate better separation under this distance-based measure, but no score proves that real customer segments exist.

Scale numerical features when their units or ranges differ, otherwise a large-range feature may dominate distances. Inspect outliers and interpret the resulting centroids in the original business context.

~~~python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

cluster_model = make_pipeline(
    StandardScaler(),
    KMeans(n_clusters=4, n_init=10, random_state=42),
)
labels = cluster_model.fit_predict(X)

scaled_X = cluster_model.named_steps["standardscaler"].transform(X)
kmeans = cluster_model.named_steps["kmeans"]
print("Inertia:", kmeans.inertia_)
print("Silhouette:", silhouette_score(scaled_X, labels))
~~~

The score is only one view. Review cluster sizes, stability across seeds and whether clusters support a useful action. For visualization, a two-dimensional projection can help, but it may distort distances.

### 3. Interpret Clusters

Describe each cluster with feature summaries such as median purchase frequency or average order value. Keep units and distributions visible. A cluster label such as “high value” is a business interpretation, not something K-Means knows.

### Practice task

Apply K-Means to a customer dataset. Scale appropriate features, plot inertia and silhouette scores for several k values, visualize clusters, and describe their characteristics. Explain one limitation of selecting k by a score alone.

**Practical objective:** Fit K-Means, compare candidate cluster counts and turn mathematical groups into checked, interpretable summaries.

**Further reading**
- [Clustering](https://scikit-learn.org/stable/modules/clustering.html)
- [KMeans](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- [Silhouette score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html)
