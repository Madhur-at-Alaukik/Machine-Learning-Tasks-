# Machine Learning – Daily Task Update
## Day 23: KNN, Naive Bayes and Linear Discriminant Analysis

KNN, Naive Bayes and LDA classify data in different ways. KNN looks for nearby examples, Naive Bayes uses conditional probabilities, and LDA separates classes with linear boundaries. Testing them on the same split makes the trade-offs easier to see.

### 1. K-Nearest Neighbors

**K-Nearest Neighbors (KNN)** stores training examples. To classify a new record, it finds the k closest examples and votes among their labels. Common distance measures include Euclidean and Manhattan distance.

KNN is sensitive to feature scale: a large-range feature can dominate distance. Scale features inside a Pipeline. A small k can be sensitive to noise; a large k smooths the boundary and may miss small groups. Prediction can be expensive because many distances are computed for each new record.

### 2. Naive Bayes

Naive Bayes uses Bayes' theorem to estimate a class from feature evidence. Its “naive” assumption is that features are conditionally independent given the class. Real features often violate this assumption, yet the model can still be a useful and fast baseline.

- **GaussianNB** models continuous features with class-specific Gaussian distributions.
- **MultinomialNB** is commonly used with non-negative word counts or TF-IDF-style text features.

### 3. Linear Discriminant Analysis

**Linear Discriminant Analysis (LDA)** models each class distribution and assigns a new example to the most likely class. The standard formulation assumes class-conditional Gaussian features with a shared covariance matrix, leading to linear decision boundaries. It can also project data into a lower-dimensional space that separates classes.

### 4. Compare Models

~~~python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.metrics import classification_report

models = {
    "KNN": make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5)),
    "Gaussian NB": GaussianNB(),
    "LDA": make_pipeline(StandardScaler(), LinearDiscriminantAnalysis()),
}

for name, model in models.items():
    model.fit(X_train, y_train)
    print(name, model.score(X_test, y_test))
    print(classification_report(y_test, model.predict(X_test)))
~~~

This example expects numerical features. Keep the same train/test split and use metrics suited to the class balance. Text data needs a text vectorizer before MultinomialNB.

### Practice task

Train KNN at several values of k, Gaussian Naive Bayes and LDA on a suitable dataset. Compare class-wise metrics, discuss scaling and identify which model assumptions seem more or less plausible. If you have text data, compare a TF-IDF plus MultinomialNB pipeline.

**Practical objective:** Compare distance-based, probabilistic and discriminant classifiers and explain their assumptions.

**Further reading**
- [Nearest Neighbors](https://scikit-learn.org/stable/modules/neighbors.html)
- [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html)
- [Linear Discriminant Analysis](https://scikit-learn.org/stable/modules/lda_qda.html)

