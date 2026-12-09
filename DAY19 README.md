# Machine Learning – Daily Task Update
## Day 19: Linear and Advanced Regression

Today’s work is a regression experiment: train several suitable models, compare predictions with actual values, and investigate their errors. One score is not enough to understand model behavior.

### 1. Regression Models to Compare

- **Linear Regression** fits a linear combination of input features.
- **Polynomial Regression** adds powers or interactions to represent some nonlinear relationships while using a linear estimator.
- **Ridge Regression** adds an L2 penalty and shrinks large coefficients.
- **Lasso Regression** adds an L1 penalty and can set some coefficients to zero.
- **Elastic Net** combines L1 and L2 penalties.

Regularized models are sensitive to feature scale. Put scaling and feature generation inside a Pipeline so transformations are learned from training folds only.

### 2. Residuals and Error Analysis

A **residual** is the observed value minus the prediction:

~~~text
residual = actual value − predicted value
~~~

Residual analysis can reveal patterns hidden by an aggregate score. Residuals scattered around zero without a clear shape may be consistent with a reasonable fit. A curve can suggest a missing nonlinear relationship; a widening spread can suggest changing error variance; a few large residuals may identify cases to investigate.

A residual is not automatically a data error. It can be a valid hard-to-predict case or point to missing information.

### 3. Select Metrics for the Problem

- **MAE** is average absolute error. It uses the target's units and is less influenced by large errors than squared-error metrics.
- **MSE** is average squared error. It penalizes large errors more strongly and has squared target units.
- **RMSE** is the square root of MSE. It returns to the target's units while still emphasizing large errors.
- **R²** compares the model with a mean-prediction reference on the evaluated data. It can be negative on test data if the model performs worse than that reference.

No metric alone identifies the best business decision. Large errors may be especially costly in demand planning, while occasional extremes may dominate MSE.

### 4. Run a Fair Comparison

The example uses the same split and metrics for all models. Polynomial feature counts can grow quickly, so start with a small degree and tune within cross-validation.

~~~python
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler, PolynomialFeatures
from sklearn.linear_model import LinearRegression, Ridge, Lasso, ElasticNet
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)
models = {
    "Linear": make_pipeline(StandardScaler(), LinearRegression()),
    "Polynomial + Ridge": make_pipeline(
        PolynomialFeatures(degree=2, include_bias=False),
        StandardScaler(),
        Ridge(alpha=1.0),
    ),
    "Lasso": make_pipeline(StandardScaler(), Lasso(alpha=0.1, max_iter=10000)),
    "Elastic Net": make_pipeline(
        StandardScaler(),
        ElasticNet(alpha=0.1, l1_ratio=0.5, max_iter=10000),
    ),
}

for name, model in models.items():
    model.fit(X_train, y_train)
    predictions = model.predict(X_test)
    mae = mean_absolute_error(y_test, predictions)
    rmse = np.sqrt(mean_squared_error(y_test, predictions))
    r2 = r2_score(y_test, predictions)
    print(f"{name}: MAE={mae:.3f}, RMSE={rmse:.3f}, R2={r2:.3f}")
~~~

Use validation or cross-validation to select a model and its settings. Evaluate the final selection on held-out test data; do not repeatedly choose a model by checking test scores.

### 5. Assumptions and Limitations

Linear regression is easiest to interpret when the conditional mean is reasonably linear, errors are not systematically structured, and observations and measurement processes fit the task. Correlated features can destabilize coefficient interpretation. Outliers can strongly influence a fit. A good predictive score does not prove causation or guarantee reliability after the data-generating process changes.

### Practice task

Train at least three regression approaches. Report MAE, RMSE and R² on the same held-out data. Plot actual versus predicted values and residuals versus predictions. Describe one error pattern, one limitation and the validation strategy used.

**Practical objective:** Compare regression models fairly, interpret common metrics and use residuals to investigate errors.

**Further reading**
- [Regression metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics)
- [Linear models](https://scikit-learn.org/stable/modules/linear_model.html)
- [Ridge](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)
- [Lasso](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html)
