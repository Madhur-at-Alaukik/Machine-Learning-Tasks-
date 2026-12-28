# Machine Learning – Daily Task Update
## Day 33: Pipelines, Explainable AI and Model Interpretation

In a production workflow, preprocessing and the model need to travel together. A pipeline keeps those steps bundled, while interpretation tools help investigate predictions. An explanation can describe model behavior, but it doesn't prove why something happened.

### 1. Pipeline and ColumnTransformer

A **Pipeline** applies transformers in order, then passes the result to the final estimator. A **ColumnTransformer** lets numerical and categorical columns use different transformations. Together they reduce training-serving mismatches and help prevent leakage during cross-validation.

### 2. Global and Local Explanations

A **global explanation** summarizes behavior across a dataset, such as which features are influential overall. A **local explanation** describes how features contributed to one prediction.

- **Permutation importance** measures how much a validation score changes when one feature is shuffled. Correlated features can share or hide importance.
- **Partial dependence plots (PDPs)** show average model predictions as one or two features vary. They can create unrealistic combinations when features are strongly related.
- **SHAP** assigns feature contributions relative to a baseline under a chosen explanation method. Results depend on the model, background data and assumptions.

~~~python
from sklearn.inspection import permutation_importance, PartialDependenceDisplay

importance = permutation_importance(
    fitted_pipeline,
    X_valid,
    y_valid,
    scoring="f1",
    n_repeats=10,
    random_state=42,
)
print(importance.importances_mean)

PartialDependenceDisplay.from_estimator(
    fitted_pipeline,
    X_valid,
    features=["age", "income"],
)
~~~

Use a held-out validation set for explanation checks. If the pipeline transforms column names or features, make sure the explanation corresponds to the inputs users understand.

### 3. Explainability Has Limits

An explanation can reveal unexpected reliance on a feature, but it does not prove that the feature caused an outcome. Correlation, data collection practices, model simplifications and the explanation method all affect interpretation. For consequential decisions, combine explanations with domain review, performance analysis across groups and clear documentation of limitations.

### Practice task

Build a preprocessing and prediction Pipeline for mixed data. Evaluate it with cross-validation, calculate permutation importance on validation data and create a PDP. Explore SHAP for a compatible model. Explain one prediction and state what the explanation cannot establish.

**Practical objective:** Build a reusable workflow and use global and local interpretation methods with appropriate caution.

**Further reading**
- [SHAP values and model insights](https://www.geeksforgeeks.org/machine-learning/leveraging-shap-values-for-model-insights-and-enhanced-performance/)
- [Interpretable Machine Learning: interpretation methods](https://christophm.github.io/interpretable-ml-book/overview.html)
