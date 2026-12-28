# Machine Learning – Daily Task Update
## Day 21: Decision Trees and Rule-Based Learning

Think of a decision tree as a short checklist: check a feature, follow the matching branch, and arrive at a prediction. That makes trees easy to inspect, but a deep tree can end up memorizing quirks in its training data.

### 1. Nodes, Splits and Leaves

A tree begins at a **root node**. Each internal node applies a feature test, such as vibration > 7.2. Branches represent the outcomes of the test. A **leaf** contains the prediction, often the majority class and class proportions among training rows that reached it.

Training chooses a feature and split point that make child groups more homogeneous than the parent. For a numerical feature, candidate splits are thresholds. For a categorical feature, the encoding and available tree implementation determine the test.

### 2. Gini, Entropy and Information Gain

**Gini impurity** and **entropy** measure how mixed the classes are in a node. Both are zero when a node contains one class and larger when several classes are mixed. At each split, the tree compares the parent impurity with the weighted impurity of its children:

~~~text
information gain = parent impurity − weighted child impurity
~~~

A split with greater gain separates the training labels more effectively. Gini and entropy often produce similar trees; neither guarantees better performance on unseen data.

### 3. Control Tree Complexity

An unrestricted tree can keep splitting until it memorizes quirks in the training set. Limit complexity with parameters such as max_depth, min_samples_split and min_samples_leaf. **Pruning** removes branches whose complexity does not justify the small improvement in training fit; cost-complexity pruning can be tuned using validation or cross-validation.

~~~python
from sklearn.tree import DecisionTreeClassifier, export_text

tree = DecisionTreeClassifier(
    criterion="gini",
    max_depth=4,
    min_samples_leaf=20,
    random_state=42,
)
tree.fit(X_train, y_train)

print(export_text(tree, feature_names=list(X_train.columns)))
~~~

A leaf-size limit can make rules less sensitive to a handful of records. Compare training and validation performance when selecting these settings.

### 4. Inspect Predictions and Feature Importance

A path through the tree explains which feature conditions led to a leaf. This is a local description of the model's rule sequence, not necessarily a complete causal explanation.

Built-in impurity-based feature importance can favor features with many possible split points and can distribute importance unpredictably across correlated features. Use held-out permutation importance as another check, and explain that importance reflects model behavior rather than causation.

### Practice task

Train a decision tree for a classification problem. Visualize or print its rules, compare a shallow and deeper tree, and inspect training and test results. Explain the path for several predictions and identify one limitation of built-in feature importance.

**Practical objective:** Train, constrain and interpret a decision tree while checking whether it generalizes.

**Further reading**
- [Decision trees](https://scikit-learn.org/stable/modules/tree.html)
- [DecisionTreeClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)

