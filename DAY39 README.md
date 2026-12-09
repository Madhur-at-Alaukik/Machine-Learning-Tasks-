# Machine Learning – Daily Task Update
## Day 39: Model Saving, Testing and Experiment Tracking

A trained model is only useful if the same preprocessing and prediction behavior can be restored later. Save the complete workflow, record how it was trained and test it after loading.

### 1. Serialize the Complete Pipeline

Serialization stores an object so it can be loaded again. For Scikit-learn, joblib is commonly used. Save the fitted preprocessing and estimator together rather than saving only the final estimator.

~~~python
import joblib

joblib.dump(fitted_pipeline, "model_pipeline.joblib")

loaded_pipeline = joblib.load("model_pipeline.joblib")
predictions = loaded_pipeline.predict(sample_inputs)
~~~

Only load model files from trusted sources. Pickle-based formats can execute code during loading. The Python and library versions should be compatible with the saved artifact.

### 2. Test Prediction Behavior

- **Unit tests** check focused components, such as input validation or feature transformation.
- **Integration tests** check that components work together, such as request parsing through preprocessing and prediction.
- Test valid examples, missing fields, unexpected categories, wrong data types and boundary values.
- Compare a known sample's prediction before and after saving/loading.

For production, validate incoming data and define clear behavior for invalid or out-of-range values. A model artifact should include expected feature names, target definition and limitations.

### 3. Experiment Tracking and Versioning

For each run, log the dataset/version, code revision, preprocessing, model parameters, metric definition, split strategy and evaluation results. An experiment tracker such as MLflow can record parameters, metrics and artifacts. Version the model and data separately; a model name alone does not identify what it learned from.

Reproducibility requires more than a random seed. Keep dependencies, feature logic, data snapshots and evaluation procedure documented.

### Practice task

Save a fitted preprocessing-and-model Pipeline, reload it in a separate script and verify prediction consistency on known examples. Write tests for valid and invalid inputs. Record parameters, metrics and dataset/model versions in an experiment log.

**Practical objective:** Preserve a complete fitted workflow and make model experiments testable and traceable.

**Further reading**
- [joblib persistence](https://joblib.readthedocs.io/en/latest/user_guide/persistence.html)
- [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/)
