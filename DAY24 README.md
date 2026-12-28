# Machine Learning – Daily Task Update
## Day 24: SVM, Boosting and Advanced Classification

For some classification problems, a straight boundary isn't enough. SVMs can use linear or nonlinear boundaries, while boosting builds a sequence of small models that correct earlier mistakes. Their strengths show up only when evaluation reflects real error costs.

### 1. Support Vector Machines

An **SVM** seeks a separating hyperplane with a wide margin between classes. The closest training points that shape the boundary are called **support vectors**.

A linear kernel creates a linear boundary. An **RBF kernel** can create nonlinear boundaries by measuring similarity in a transformed feature space. SVMs are sensitive to feature scale, so standardize inside a Pipeline. The regularization parameter C controls the trade-off between a wider margin and errors on training points; RBF also uses gamma to control how local the influence of examples is.

### 2. Boosting

**Boosting** builds models sequentially so later learners focus on mistakes or residual patterns left by earlier ones. AdaBoost reweights difficult examples; Gradient Boosting fits new trees to gradients of a loss function. XGBoost and LightGBM are popular optimized implementations with additional regularization and engineering choices.

Bagging trains models independently on resampled data and aggregates them. Boosting adds learners in sequence. Boosting can be powerful on tabular data, but it requires careful validation and tuning to avoid overfitting.

### 3. Imbalanced Classes and Probability Calibration

Accuracy can look high when the majority class dominates. Inspect the confusion matrix, recall, precision, F1 and precision-recall curve. Class weighting can make errors on a minority class matter more during training, but it does not guarantee a desired recall or threshold.

A model is **calibrated** when predicted probabilities agree with observed frequencies over groups of predictions. Calibration matters when decisions use probabilities as risk estimates. Check calibration on data separate from model fitting; threshold choice and calibration are related but distinct.

~~~python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
from sklearn.metrics import classification_report

svm = make_pipeline(
    StandardScaler(),
    SVC(kernel="rbf", C=1.0, gamma="scale", class_weight="balanced")
)
svm.fit(X_train, y_train)
print(classification_report(y_test, svm.predict(X_test)))
~~~

This example shows a scaled RBF SVM with class weights. Compare linear and RBF kernels using the same validation strategy. Probability calibration can be added using Scikit-learn's calibration tools when probabilities are needed.

### Practice task

Compare a scaled linear SVM, an RBF SVM and a boosting classifier. Use an imbalanced dataset or create an imbalanced split, report class-wise results and investigate calibration if probabilities matter. Explain why accuracy alone is not sufficient.

**Practical objective:** Compare margin-based and boosting classifiers while addressing scale, class imbalance and probability quality.

**Further reading**
- [Support Vector Machines](https://scikit-learn.org/stable/modules/svm.html)
- [Ensemble methods](https://scikit-learn.org/stable/modules/ensemble.html)
- [Probability calibration](https://scikit-learn.org/stable/modules/calibration.html)

