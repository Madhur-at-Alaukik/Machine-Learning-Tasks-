# Machine Learning – Daily Task Update
## Day 18: Scikit-learn and Baseline Model Development

Scikit-learn offers a consistent interface for preparing data, fitting estimators, making predictions and evaluating models. A simple baseline gives a reference before investing in a more complex model.

### 1. Estimators, Transformers and Predictors

An **estimator** learns from data using fit(X, y). A **transformer** also changes the input representation: fit(X) learns transformation values, transform(X) applies them, and fit_transform(X) combines those steps when appropriate.

A **predictor** provides predict(X). Classifiers may also provide predict_proba(X) when they support probability estimates. A Pipeline combines transformers and a final predictor, and can be fitted and used like one estimator.

### 2. Establish a Baseline

A baseline is a simple model or rule that gives a minimum reference. For classification, a majority-class predictor is a useful starting point; for regression, predicting the training-set mean is a basic baseline. Evaluate it using the same split and metric as candidate models.

A baseline answers: “Does the proposed model improve on a simple approach?” It is not necessarily suitable for production.

### 3. Train a Baseline and a Classifier

~~~python
from sklearn.model_selection import train_test_split
from sklearn.dummy import DummyClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, stratify=y, random_state=42
)

baseline = DummyClassifier(strategy="most_frequent")
baseline.fit(X_train, y_train)

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000, random_state=42),
)
model.fit(X_train, y_train)

baseline_predictions = baseline.predict(X_test)
model_predictions = model.predict(X_test)

print("Baseline accuracy:", accuracy_score(y_test, baseline_predictions))
print("Model accuracy:", accuracy_score(y_test, model_predictions))
print(classification_report(y_test, model_predictions))
~~~

Accuracy alone may mislead when classes are imbalanced. Read per-class precision, recall and F1-score and relate errors to the task.

### 4. Reproducible Model Development

Use a fixed random_state for randomized operations when repeatability helps comparisons. Record the split method, data version, features, target, model configuration and metrics. Estimators expose parameters through get_params() and set_params().

The default score() depends on the estimator: classifiers commonly return accuracy, while regressors commonly return R². For clear reporting, call the metric you intend to use explicitly.

### 5. A Repeatable Workflow

1. Define the target and what one row represents.
2. Separate features from the target.
3. Split using a strategy that matches the data structure.
4. Fit preprocessing and a baseline on training data.
5. Train a candidate estimator.
6. Evaluate on validation data using suitable metrics.
7. Keep test data for final evaluation after choices are made.

### Practice task

Load a suitable Scikit-learn dataset, define X and y, create an appropriate split and train a dummy baseline plus Logistic Regression. Compare results, explain what each metric says and document the split and random seed.

**Practical objective:** Use the Scikit-learn fit/predict workflow, establish a baseline and record a repeatable experiment.

**Further reading**
- [Scikit-learn estimator API](https://scikit-learn.org/stable/developers/develop.html#estimators)
- [Dummy estimators](https://scikit-learn.org/stable/modules/model_evaluation.html#dummy-estimators)
- [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
