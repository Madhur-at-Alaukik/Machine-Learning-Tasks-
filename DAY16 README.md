# Machine Learning – Daily Task Update
## Day 16: Preprocessing and Encoding Data

Raw business data is rarely ready for a model. It may contain missing values, text categories and numerical columns on very different scales. Preprocessing creates a consistent representation while learning each transformation from training data only.

### 1. Numerical and Categorical Features

A **numerical feature** represents a quantity, such as age, income or temperature. A **categorical feature** represents a group or label, such as region, product type or account status.

Check a column's meaning before transforming it. An ID may contain digits but is not necessarily a quantity. A month number may be numeric in storage but behave like a category in the problem.

### 2. Missing Values and Encoding

Imputation fills missing values using a rule learned from training examples. Median imputation is less affected by extreme values than mean imputation. Most-frequent imputation is a simple option for categorical columns. Do not assume missing means zero: zero may be a real measurement.

**One-hot encoding** creates indicator columns for categories without a natural order, such as city or payment method. **Ordinal encoding** maps genuinely ordered categories, such as low, medium and high, to numbers. Arbitrarily encoding colors as 0, 1 and 2 would imply an order that does not exist. Configure encoders to handle categories first seen at prediction time.

### 3. Scaling Numerical Features

- **Standardization** subtracts the training mean and divides by its standard deviation. It is often useful for linear models, KNN and SVM.
- **Min-max scaling** maps values into a range, commonly 0 to 1. Extreme values can strongly affect the range.
- **Robust scaling** uses the median and interquartile range, so it is less affected by extreme values.

Tree-based models usually do not require scaling. Scaling is useful for many distance-based methods and optimization-based models.

### 4. Fit Preprocessing on Training Data Only

A transformer uses fit to learn values such as a median or mean, then transform to apply the learned rule. Fit on training data and apply the result to validation or test data without refitting. A Pipeline and ColumnTransformer keep these steps together.

~~~python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split

numeric = ["age", "income"]
categorical = ["region", "account_type"]

numeric_steps = Pipeline([
    ("impute", SimpleImputer(strategy="median")),
    ("scale", StandardScaler()),
])
categorical_steps = Pipeline([
    ("impute", SimpleImputer(strategy="most_frequent")),
    ("encode", OneHotEncoder(handle_unknown="ignore")),
])

preprocess = ColumnTransformer([
    ("numeric", numeric_steps, numeric),
    ("categorical", categorical_steps, categorical),
])
model = Pipeline([
    ("preprocess", preprocess),
    ("classifier", LogisticRegression(max_iter=1000)),
])

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, stratify=y, random_state=42
)
model.fit(X_train, y_train)
print("Test accuracy:", model.score(X_test, y_test))
~~~

The example assumes a binary target and the listed columns exist in X. Keep the fitted pipeline with the model so inference uses the same transformations.

### Practice task

Choose a mixed-type dataset. Identify numeric and categorical columns, count missing values, select imputation and encoding strategies, and build a Pipeline with a ColumnTransformer. If appropriate, compare a distance-based model before and after scaling. Explain why fitting preprocessing before splitting would leak information.

**Practical objective:** Build repeatable preprocessing for mixed data and prevent leakage by fitting transformations on training data only.

**Further reading**
- [Preprocessing data](https://scikit-learn.org/stable/modules/preprocessing.html)
- [ColumnTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html)
- [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
