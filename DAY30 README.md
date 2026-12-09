# Machine Learning – Daily Task Update
## Day 30: Model Evaluation Metrics

Evaluation translates predictions into evidence about model behavior. Select metrics according to the task, class balance and cost of errors rather than reporting a single convenient number.

### 1. Confusion Matrix and Classification Metrics

For binary classification, the confusion matrix counts true positives (TP), true negatives (TN), false positives (FP) and false negatives (FN).

- **Accuracy:** fraction of all predictions that are correct.
- **Precision:** among predicted positives, the share that are actually positive.
- **Recall (sensitivity):** among actual positives, the share the model finds.
- **Specificity:** among actual negatives, the share correctly identified.
- **F1-score:** harmonic mean of precision and recall.

Accuracy can be misleading when positives are rare. A fraud model that predicts “not fraud” for every transaction may be highly accurate yet catch no fraud. Precision-recall curves are often informative when the positive class is rare.

### 2. Thresholds and Curves

A classifier may rank examples using scores or probabilities. Changing the decision threshold changes false positives and false negatives, and therefore precision and recall.

**ROC-AUC** summarizes the ranking trade-off between true-positive and false-positive rates across thresholds. **PR-AUC** focuses on precision and recall. Neither chooses the operational threshold, and AUC values do not show whether probabilities are calibrated.

~~~python
from sklearn.metrics import (
    confusion_matrix, accuracy_score, precision_score,
    recall_score, f1_score, roc_auc_score, average_precision_score
)

scores = model.predict_proba(X_test)[:, 1]
predictions = (scores >= 0.50).astype(int)

print(confusion_matrix(y_test, predictions))
print("Accuracy:", accuracy_score(y_test, predictions))
print("Precision:", precision_score(y_test, predictions))
print("Recall:", recall_score(y_test, predictions))
print("F1:", f1_score(y_test, predictions))
print("ROC-AUC:", roc_auc_score(y_test, scores))
print("PR-AUC:", average_precision_score(y_test, scores))
~~~

Check which column corresponds to the positive class before selecting probabilities. For multiclass or non-standard labels, specify class labels and averaging choices explicitly.

### 3. Regression Metrics

- **MAE** averages absolute errors and stays in the target's units.
- **MSE** squares errors, penalizing large misses more strongly.
- **RMSE** is the square root of MSE and returns to the target's units.
- **R²** compares predictions with a mean-target reference and can be negative on held-out data.

### 4. Metric Selection in Practice

Write down what a false positive and a false negative mean operationally. Consider review capacity, impact on customers and whether errors have unequal costs. Select a threshold on validation data, then report the final model once on untouched test data. Report per-group performance where appropriate; overall scores can conceal weak results for a subgroup.

### Practice task

Evaluate one classifier and one regressor. Plot a confusion matrix and ROC or precision-recall curve for the classifier where appropriate. Compare thresholds and explain which metric matters most for a stated use case. Report MAE and RMSE for regression and explain their units.

**Practical objective:** Choose and interpret evaluation metrics that match model behavior and the real cost of errors.

**Further reading**
- [Classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics)
- [Regression metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics)
- [Threshold tuning](https://scikit-learn.org/stable/modules/classification_threshold.html)
