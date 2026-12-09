# Machine Learning – Daily Task Update
## Day 17: Regression Foundations and Regularization

Regression predicts a numerical target, such as delivery time, demand or property price. This lesson introduces linear relationships and how regularization can control model complexity.

### 1. Linear and Polynomial Regression

Simple linear regression predicts a target using an intercept and one feature multiplied by a learned coefficient. Multiple linear regression combines several features. Coefficients describe the model's estimated relationship with inputs, holding the other included features fixed; they do not prove causation.

Polynomial features add powers or interactions, such as x² or x1 × x2, so a linear estimator can fit some curved patterns. More terms increase flexibility and can overfit, so compare candidate degrees using validation data rather than training fit alone.

### 2. Regularization Controls Coefficient Size

**Regularization** adds a penalty for large coefficients to the training objective. It trades some training fit for a model that may work more reliably on unseen data. Select penalty strength using validation or cross-validation.

- **Ridge (L2):** Shrinks coefficients toward zero, usually without making them exactly zero. It can stabilize estimates when features are correlated.
- **Lasso (L1):** Can shrink some coefficients to zero, acting as a form of feature selection. With strongly correlated features, which one is retained may be unstable.
- **Elastic Net:** Combines L1 and L2 penalties and can be useful with many correlated predictors.

Feature scales affect penalty strength, so scale inputs inside a Pipeline when comparing regularized linear models.

### 3. Multicollinearity

**Multicollinearity** means two or more input features contain overlapping information. Coefficients may become unstable or difficult to interpret even if predictions remain useful. Inspect feature relationships, use domain knowledge and consider regularization. Removing a correlated feature is not always necessary; the right choice depends on whether the goal is prediction, interpretation or both.

### 4. Fit and Evaluate a Regularized Model

This example expands features and fits Ridge. Split before fitting transformations.

~~~python
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures, StandardScaler
from sklearn.linear_model import Ridge
from sklearn.metrics import mean_absolute_error, mean_squared_error

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)
model = make_pipeline(
    PolynomialFeatures(degree=2, include_bias=False),
    StandardScaler(),
    Ridge(alpha=1.0),
)
model.fit(X_train, y_train)
predictions = model.predict(X_test)

mae = mean_absolute_error(y_test, predictions)
rmse = np.sqrt(mean_squared_error(y_test, predictions))
print("MAE:", mae)
print("RMSE:", rmse)
~~~

The value of alpha controls Ridge regularization: larger values apply a stronger penalty. Tune it on training data with cross-validation; do not repeatedly select it from the final test score.

### Practice task

Fit Linear Regression, Polynomial Regression, Ridge, Lasso and Elastic Net to a suitable regression dataset. Compare MAE, RMSE and R² on held-out data. Vary polynomial degree and regularization strength, then explain which model appears to overfit or underfit. Inspect residuals before choosing a final model.

**Practical objective:** Fit and compare regression models, understand regularization and recognize how correlated or nonlinear features affect results.

**Further reading**
- [Linear models](https://scikit-learn.org/stable/modules/linear_model.html)
- [Ridge](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)
- [Lasso](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html)
- [PolynomialFeatures](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html)
