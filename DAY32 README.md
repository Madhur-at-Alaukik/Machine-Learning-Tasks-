# Machine Learning – Daily Task Update
## Day 32: Hyperparameter Tuning and Model Optimization

A model learns **parameters** from data, such as regression coefficients. **Hyperparameters** are settings chosen before or around fitting, such as tree depth, regularization strength or number of neighbors. Tuning searches for settings that work well on validation data.

### 1. Grid Search and Random Search

**GridSearchCV** evaluates every specified combination. It is clear and useful for small, carefully chosen search spaces, but cost grows multiplicatively with each parameter.

**RandomizedSearchCV** samples a fixed number of combinations from distributions or lists. It can cover a wider space with a controlled compute budget, especially when only a few settings strongly affect performance.

Choose the scoring metric before searching. For imbalanced classification, accuracy may select a poor model; use an appropriate metric such as recall, F1 or average precision.

### 2. Tune Inside Cross-Validation

~~~python
from sklearn.model_selection import GridSearchCV, StratifiedKFold
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipeline = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000),
)
parameter_grid = {
    "logisticregression__C": [0.01, 0.1, 1.0, 10.0],
    "logisticregression__class_weight": [None, "balanced"],
}
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

search = GridSearchCV(
    pipeline,
    parameter_grid,
    scoring="f1",
    cv=cv,
    n_jobs=-1,
)
search.fit(X_train, y_train)

print("Best settings:", search.best_params_)
print("Mean validation score:", search.best_score_)
final_model = search.best_estimator_
print("Final test score:", final_model.score(X_test, y_test))
~~~

The double underscore addresses a step's parameter inside a Pipeline. Keep the test data out of search. If the final score is used to make more choices, the test set is no longer a clean final check.

### 3. Nested Cross-Validation and Fair Comparison

When data is limited, **nested cross-validation** uses an inner loop for tuning and an outer loop for estimating the tuned workflow's performance. It reduces optimism from selecting settings on the same folds used for reporting.

Compare candidates with the same folds, features, preprocessing and scoring rule. Include compute time and operational complexity when they matter; the highest score may not justify a costly or difficult-to-maintain model.

### Practice task

Define a small hyperparameter search for a tree or SVM. Run grid and randomized search with the same validation design, compare score and compute cost, then evaluate the selected workflow on held-out test data. Explain why nested CV can be useful.

**Practical objective:** Tune a model without leaking validation information into the test evaluation and account for search cost.

**Further reading**
- [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html)
- [RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
- [Nested versus non-nested cross-validation](https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html)
