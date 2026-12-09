# Machine Learning – Daily Task Update
## Day 27: Hierarchical Clustering, DBSCAN and Gaussian Mixtures

Clustering algorithms define a “group” in different ways. Comparing their assumptions helps choose an approach that fits the data's shape, density and intended use.

### 1. Hierarchical Clustering

**Agglomerative clustering** starts with each observation as its own cluster and repeatedly merges nearby clusters. Linkage specifies the distance between groups: single uses the closest pair, complete the farthest pair, and average the average pairwise distance. Ward linkage merges groups to limit the increase in within-cluster variance.

A **dendrogram** displays the merge sequence and distances. Cutting it at a chosen height yields a selected number of clusters. Hierarchical clustering can be expensive for large datasets and is sensitive to distance and scaling.

### 2. DBSCAN

**DBSCAN** groups dense regions and marks sparse observations as noise. A point is a core point if it has enough neighbors within radius eps. min_samples sets the neighbor threshold. DBSCAN can find irregularly shaped clusters and does not require the number of clusters in advance, but results depend strongly on feature scaling and density settings.

Some datasets have varying densities, which one eps value cannot represent well. A noise label is not automatically an erroneous record.

### 3. Gaussian Mixture Models

A **Gaussian Mixture Model (GMM)** represents data as a weighted combination of Gaussian distributions. It assigns each point probabilities of belonging to each component, so it provides **soft clustering**. K-Means assigns each point to one nearest centroid, so its labels are **hard clustering**.

GMM can model elliptical groups and uncertainty, but it assumes a mixture of Gaussian shapes and may be sensitive to initialization or component count.

### 4. Compare Clustering Approaches

~~~python
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import AgglomerativeClustering, DBSCAN
from sklearn.mixture import GaussianMixture

X_scaled = StandardScaler().fit_transform(X)

hierarchical = AgglomerativeClustering(n_clusters=4, linkage="ward")
hierarchical_labels = hierarchical.fit_predict(X_scaled)

density = DBSCAN(eps=0.5, min_samples=5)
density_labels = density.fit_predict(X_scaled)  # -1 indicates noise

mixture = GaussianMixture(n_components=4, random_state=42)
mixture.fit(X_scaled)
mixture_labels = mixture.predict(X_scaled)
mixture_probabilities = mixture.predict_proba(X_scaled)
~~~

The example illustrates model APIs, not universal settings. Select distances and parameters for the actual data. Use cluster sizes, visualizations, stability checks and domain interpretation; internal metrics such as silhouette do not replace context.

### Practice task

Apply hierarchical clustering and draw a dendrogram on a manageable sample. Fit DBSCAN on scaled data and inspect its noise points. Fit a GMM and compare hard assignments with component probabilities. Explain when each method's assumptions might be useful.

**Practical objective:** Compare hierarchical, density-based and probabilistic clustering and interpret their different assignments.

**Further reading**
- [Clustering](https://scikit-learn.org/stable/modules/clustering.html)
- [AgglomerativeClustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)
- [GaussianMixture](https://scikit-learn.org/stable/modules/generated/sklearn.mixture.GaussianMixture.html)
