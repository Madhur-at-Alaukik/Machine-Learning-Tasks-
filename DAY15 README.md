# Machine Learning – Daily Task Update
## Day 15: Training, Validation, Testing and Data Leakage

A model should be judged on examples it did not learn from. A careful split helps estimate future performance and prevents development decisions from using test answers.

### 1. Training, Validation and Test Sets

- **Training set:** Used to learn model parameters.
- **Validation set:** Used during development to compare models, select features and tune hyperparameters.
- **Test set:** Kept aside for a final estimate after choices are complete.

The right proportions depend on dataset size. The test set should not guide repeated model selection; otherwise it has become part of the development data.

### 2. Match the Split to the Data

A random split works when rows are independent and represent the same population. For classification, stratification keeps class proportions approximately similar in each subset.

~~~python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, stratify=y, random_state=42
)
~~~

Some data needs a different split. With **grouped data**, keep every record from one person, machine or location in the same subset. For **time-ordered data**, train on earlier records and evaluate on later ones; shuffling could allow future information to influence past predictions.

~~~python
df = df.sort_values("date")
cutoff = int(len(df) * 0.80)
train_df = df.iloc[:cutoff]
test_df = df.iloc[cutoff:]
~~~

### 3. Underfitting, Overfitting and Generalization

**Underfitting** happens when a model is too simple to learn useful patterns and performs poorly on training and unseen data.

**Overfitting** happens when a model learns noise or details specific to its training examples. Training performance is strong, but validation or test performance is much worse.

**Generalization** describes how well the learned pattern works on new examples from the intended use setting. A gap between training and validation performance is a warning, but the metric and split must also match the real problem.

### 4. Data Leakage

**Data leakage** occurs when model development uses information that would not be available at prediction time. It can make evaluation scores look unrealistically high.

A common preprocessing leak is fitting a scaler before the data is split. Use a Pipeline so it learns scaling values from training data only:

~~~python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=1000)
)
model.fit(X_train, y_train)

print("Train score:", model.score(X_train, y_train))
print("Test score:", model.score(X_test, y_test))
~~~

Other leakage risks include future outcomes, fields recorded after a decision, duplicate entities across subsets, or features derived from the target.

### 5. Reproducibility

A fixed random_state makes randomized operations repeatable and helps compare experiments. It does not guarantee identical results across every computer or library version. Record data versions, split strategy, code and package versions.

### Practice task

Create a stratified train/test split for a classification dataset. Train a simple baseline and a candidate model. Compare training and test results, explain whether they suggest underfitting or overfitting, and describe one possible leakage risk and how to prevent it.

**Practical objective:** Create a split that reflects the prediction setting, keep test data out of training decisions and recognize leakage risks.

**Further reading**
- [train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)
- [Common pitfalls and data leakage](https://scikit-learn.org/stable/common_pitfalls.html)
- [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)
