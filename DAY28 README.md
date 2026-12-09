# Machine Learning – Daily Task Update
## Day 28: Dimensionality Reduction and PCA

A dataset with many features can be difficult to visualize, store, model and interpret. Dimensionality reduction represents data with fewer variables, but the reduced representation may lose information.

### 1. Principal Component Analysis

**Principal Component Analysis (PCA)** finds new perpendicular directions, called principal components, that capture as much variance as possible. The first component captures the largest possible variance; each later component captures the most remaining variance while staying orthogonal to earlier components.

PCA is sensitive to feature scale. Standardize numerical features when their units differ. The **explained variance ratio** reports the share of variance represented by each component. It helps describe compression, but high explained variance does not guarantee that the components preserve information useful for a target.

~~~python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

pca_model = make_pipeline(
    StandardScaler(),
    PCA(n_components=2),
)
X_2d = pca_model.fit_transform(X)

pca = pca_model.named_steps["pca"]
print("Explained variance:", pca.explained_variance_ratio_)
print("Cumulative:", pca.explained_variance_ratio_.sum())
~~~

For predictive modeling, fit scaling and PCA only on training folds, typically inside a Pipeline with the estimator. Do not fit PCA on the full dataset before evaluation.

### 2. t-SNE and UMAP

**t-SNE** and **UMAP** are nonlinear techniques often used to visualize high-dimensional data in two or three dimensions. They aim to preserve aspects of local neighborhood structure, but can distort global distances and cluster sizes. Different settings or random seeds can produce different plots.

A 2D plot is an exploratory view, not proof of natural clusters or predictive separation. Do not infer business segments solely from visual islands.

### 3. Visualization Versus Prediction

Use PCA as a model preprocessing step only when it benefits validation performance or operational needs. For visualization, label the axes with components and explained variance where available, keep track of how data was transformed, and compare the picture with original-feature summaries.

### Practice task

Standardize a numerical dataset, apply PCA, plot the first two components and graph cumulative explained variance. Explore t-SNE or UMAP if available. Compare the visual patterns with original data and explain why the plot alone cannot establish true clusters.

**Practical objective:** Reduce feature dimensions, interpret explained variance and understand the limits of low-dimensional visualizations.

**Further reading**
- [PCA](https://scikit-learn.org/stable/modules/decomposition.html#principal-component-analysis-pca)
- [PCA estimator](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [t-SNE](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html)
