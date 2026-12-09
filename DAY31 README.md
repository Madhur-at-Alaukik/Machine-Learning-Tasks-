# Machine Learning – Daily Task Update
## Day 31: Cross-Validation and Model Generalization

A single train/validation split can give a noisy estimate, especially on small datasets. Cross-validation repeats model fitting over several train/validation partitions to show how sensitive performance is to the chosen sample.

### 1. K-Fold and Stratified K-Fold

In **K-fold cross-validation**, data is divided into k folds. Each fold is used once for validation while the others train the model. Report the mean and spread of the scores, not just one lucky fold.

For classification, **StratifiedKFold** tries to preserve class proportions. Use a Pipeline so every preprocessing step is fitted only on each fold's training portion.

~~~python
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))

scores = cross_val_score(model, X, y, cv=cv, scoring="f1")
print("Fold scores:", scores)
print("Mean:", scores.mean(), "Spread:", scores.std())
~~~

### 2. Respect Groups and Time

Use **GroupKFold** when records from the same person, customer, machine or site must not appear in both training and validation folds. Otherwise the model may recognize entity-specific information rather than learn patterns that generalize to new entities.

Use **time-aware validation** for temporal prediction. Train on the past and validate on a later period. Ordinary random folds can leak future patterns into training.

### 3. Learning Curves and Test-Set Contamination

A **learning curve** compares training and validation performance as the amount of training data grows. Persistently poor scores on both sets can suggest underfitting; a large gap can suggest overfitting or data mismatch.

Repeatedly checking the final test set while changing the model makes it part of the selection process. Use cross-validation or a validation set for choices, then evaluate the selected workflow on test data once.

### Practice task

Compare a holdout score with StratifiedKFold scores for a classifier. If the dataset contains repeated users or machines, use GroupKFold and compare. For sequential data, use a time-aware split. Plot a learning curve and explain what the gap and trend suggest.

**Practical objective:** Estimate model variability with a validation scheme that respects class balance, groups or time.

**Further reading**
- [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)
- [GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)
- [Learning curves](https://scikit-learn.org/stable/modules/learning_curve.html)
