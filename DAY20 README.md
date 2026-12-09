# Machine Learning – Daily Task Update
## Day 20: Logistic Regression and Classification Fundamentals

Classification predicts a category such as churn/no churn, approved/rejected or fraud/not fraud. Logistic Regression is a classification algorithm despite the word “regression” in its name.

### 1. From a Linear Score to a Probability

For binary classification, the model calculates a weighted score z from the input features and a bias. The **sigmoid** function converts z into a number between 0 and 1:

~~~text
sigmoid(z) = 1 / (1 + exp(−z))
~~~

This is the model's estimated probability for the positive class. The model learns weights by minimizing a classification loss based on observed labels. The score is linear in the supplied features, so its boundary is a line in two dimensions or a hyperplane with more features.

A probability is an estimate, not a guarantee. Check calibration when decisions depend on interpreting a score such as 0.8 as an 80% likelihood.

### 2. Decision Thresholds

A threshold converts probability into a class. At the common 0.5 threshold, probabilities at or above 0.5 are classified as positive. Lowering the threshold generally catches more positives but can create more false alarms; raising it generally reduces false alarms but can miss more positives.

A threshold is a decision setting, not a universal constant. Choose it with validation data and the costs and capacity of the process. For example, a fraud team balances losses from missed fraud against review cost and customer impact.

### 3. Multiclass Classification: Softmax and One-vs-Rest

For several mutually exclusive classes, **softmax** turns class scores into probabilities that sum to 1. Scikit-learn LogisticRegression uses a multinomial objective for multiclass problems with supported solvers other than liblinear.

**One-vs-Rest (OvR)** trains one binary classifier per class: one asks “is this class or not?” for each class. The class with the strongest score is selected. OvR is an alternative strategy that can wrap a binary classifier.

### 4. Train and Inspect a Binary Classifier

~~~python
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix, classification_report

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, stratify=y, random_state=42
)
model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000, random_state=42),
)
model.fit(X_train, y_train)

classifier = model.named_steps["logisticregression"]
print("Class order:", classifier.classes_)

probabilities = model.predict_proba(X_test)
positive_class = 1
positive_column = list(classifier.classes_).index(positive_class)
positive_probability = probabilities[:, positive_column]

threshold = 0.50
predictions = (positive_probability >= threshold).astype(int)
print(confusion_matrix(y_test, predictions))
print(classification_report(y_test, predictions))
~~~

This code assumes the positive label is the integer 1. If labels use different values, update positive_class and the final prediction logic. The confusion matrix shows false positives and false negatives; precision and recall describe different aspects of these errors.

Compare alternate thresholds on validation data. Keep the final test set untouched until the model and threshold are selected.

### 5. Limitations and Practical Checks

Logistic Regression models a linear relationship between features and log-odds. It can miss curved or interaction patterns unless suitable features are added. Scale numerical features for reliable optimization and regularization. With imbalanced classes, accuracy can hide poor positive-class recall, so inspect class-wise metrics and a suitable precision-recall or ROC curve.

Check that features are available when prediction is made, split related or time-ordered data appropriately, and avoid fitting preprocessing on test data. A good score can still result from leakage or an evaluation setup that does not match deployment.

### Practice task

Train Logistic Regression on a binary dataset. Print class probabilities, inspect class ordering, compare at least two thresholds and explain how the confusion matrix changes. If a suitable multiclass dataset is available, train a multiclass model and describe how its probability output differs from the binary case.

**Practical objective:** Train binary and multiclass classifiers, interpret probabilities and decision thresholds, and evaluate class-specific errors.

**Further reading**
- [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [Classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics)
- [Threshold tuning](https://scikit-learn.org/stable/modules/classification_threshold.html)
