# Machine Learning – Daily Task Update
## Day 22: Random Forest and Ensemble Learning

One tree can be unstable: a small change in the training rows may give it different splits. A Random Forest combines trees trained with varied samples and feature choices, which often makes its predictions steadier.

### 1. Bagging and Bootstrap Samples

**Bagging** means training models on different bootstrap samples: samples drawn from the training data with replacement. Each tree sees a slightly different dataset. At prediction time, trees vote for a class or average their numerical predictions.

A Random Forest also considers a random subset of features when looking for each split. This reduces similarity between trees, helping their errors cancel when predictions are aggregated.

### 2. Train and Compare Trees

~~~python
from sklearn.ensemble import RandomForestClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import classification_report

single_tree = DecisionTreeClassifier(
    max_depth=6, min_samples_leaf=5, random_state=42
)
forest = RandomForestClassifier(
    n_estimators=300,
    max_depth=10,
    min_samples_leaf=3,
    random_state=42,
    n_jobs=-1,
)

single_tree.fit(X_train, y_train)
forest.fit(X_train, y_train)

print("Tree test score:", single_tree.score(X_test, y_test))
print("Forest test score:", forest.score(X_test, y_test))
print(classification_report(y_test, forest.predict(X_test)))
~~~

For regression, use RandomForestRegressor and evaluate with regression metrics. More trees can stabilize estimates but increase memory and prediction time. Tree depth and leaf size control the complexity of each tree.

### 3. Feature Importance and Limitations

Impurity-based feature importance summarizes how much a feature reduced node impurity across the forest. It can favor continuous or high-cardinality features and can be misleading when predictors are correlated. Compare with permutation importance on held-out data and with domain knowledge.

Forests often perform well on tabular data with limited feature engineering, but they can use substantial memory, produce less transparent rules than one small tree, and cannot safely extrapolate numerical trends far beyond their training range.

### 4. Out-of-Bag Estimates

Because each bootstrap sample leaves out some training rows, a tree can predict the rows it did not see. Aggregating these **out-of-bag (OOB)** predictions gives an internal estimate of performance when bootstrap sampling is enabled. OOB is useful during development, but it does not replace a test set that represents the intended deployment setting.

### Practice task

Compare a single decision tree with a Random Forest on the same split. Vary the number of trees and depth, record class-appropriate metrics, and compare at least two feature-importance views. Explain what bagging and random feature selection contribute.

**Practical objective:** Understand how a forest aggregates diverse trees and compare its predictive and interpretive trade-offs.

**Further reading**
- [Ensemble methods](https://scikit-learn.org/stable/modules/ensemble.html)
- [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)

