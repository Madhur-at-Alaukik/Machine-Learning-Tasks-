# Machine Learning – Daily Task Update
## Day 29: Anomaly Detection

An **anomaly** is an observation that is unusual relative to an expected pattern in a particular context. It may indicate a fault, fraud, data-quality problem or simply a rare but valid event. Investigate before removing or blocking it.

### 1. Statistical Methods

The Z-score measures how many standard deviations a value is from the mean. The IQR rule flags values below Q1 − 1.5 × IQR or above Q3 + 1.5 × IQR. These methods are straightforward for individual numeric features, but can miss unusual combinations and may be poor fits for skewed or multimodal data.

### 2. Isolation Forest and Local Outlier Factor

**Isolation Forest** randomly splits features and values. Anomalies tend to be isolated in fewer splits because they are rarer and different. The model produces an anomaly score and a decision based on a threshold or expected outlier proportion.

**Local Outlier Factor (LOF)** compares the local density around a point with the density around its neighbors. A point can be unusual compared with its neighborhood even if its raw values are not globally extreme.

**One-Class SVM** learns a boundary around most examples and can flag points outside that learned region. It is sensitive to scaling and parameter choices.

### 3. Fit and Inspect an Isolation Forest

~~~python
from sklearn.ensemble import IsolationForest
from sklearn.preprocessing import StandardScaler

X_scaled = StandardScaler().fit_transform(X)

detector = IsolationForest(
    n_estimators=200,
    contamination="auto",
    random_state=42,
)
labels = detector.fit_predict(X_scaled)  # -1 is flagged; 1 is inlier
scores = detector.decision_function(X_scaled)

anomalies = X.loc[labels == -1].copy()
anomalies["anomaly_score"] = scores[labels == -1]
print(anomalies.head())
~~~

For evaluation on future data, fit scaling and detection only on training data, then apply the fitted transformations. The default score is not a probability of failure. Review flagged records and choose thresholds according to investigation capacity and error costs.

### 4. Evaluation Without Labels

Anomaly detection is difficult when there is no reliable ground truth. A model can flag unusual points without identifying harmful cases. Where possible, obtain expert review, historical incidents or delayed outcomes, and measure the precision of investigations. Check detection rates across machines, regions or customer groups so data coverage gaps do not create systematic alerts.

### Practice task

Apply Z-score and IQR rules, Isolation Forest and LOF to suitable numerical data. Compare the records flagged, visualize them and investigate examples. Explain why an outlier is not automatically an error and how you could evaluate alerts if labels are scarce.

**Practical objective:** Identify unusual observations, compare anomaly methods and design a sensible review process when labels are limited.

**Further reading**
- [Novelty and outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html)
- [IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)
- [LocalOutlierFactor](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.LocalOutlierFactor.html)
