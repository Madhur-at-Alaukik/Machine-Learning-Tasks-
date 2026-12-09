# Machine Learning – Daily Task Update
## Day 44: Capstone Model Development, Testing and Deployment

This day turns a baseline into a tested end-to-end workflow. Model selection should use evidence from validation, and the final test data should remain separate until the choice is complete.

### 1. Compare and Select Models

Train at least two suitable algorithms using the same split strategy and preprocessing safeguards. Use cross-validation or a validation set to tune hyperparameters. Compare task-appropriate metrics, error patterns, compute needs, interpretability and operational constraints.

Perform **error analysis**: inspect representative false positives, false negatives or large regression errors. Look for systematic issues such as missing groups, measurement problems, temporal shifts or underrepresented cases. Select a model because it fits the stated objective and constraints, not because it is the most complex.

### 2. Finalize and Test the Pipeline

After selecting a model, evaluate it once on held-out test data. Save the complete fitted preprocessing and model pipeline. Reload it and verify predictions on known examples. Test valid, invalid and missing inputs. Keep an experiment record with dataset version, code, parameters, split and metrics.

### 3. Integrate and Document

Connect the saved pipeline to an application or API. Document required dependencies, setup steps, expected input schema, sample request and response, evaluation method, limitations and known risks. If deployment is feasible, use a staged environment and verify the endpoint after release.

~~~text
Final review
[ ] Baseline and candidate models compared fairly
[ ] Tuning used validation data, not the final test set
[ ] Test metrics and class-wise/error analysis reported
[ ] Complete pipeline saved and reload-tested
[ ] API or application validates inputs
[ ] Setup instructions and limitations documented
[ ] Deployment and rollback approach recorded
~~~

### Practice task

Train and compare at least two appropriate models. Tune them, select one with validation evidence, evaluate on held-out data, analyze errors, save and reload the pipeline, integrate it into an API or application, then document testing and deployment.

**Practical objective:** Deliver a reproducible model workflow with evidence, error analysis and a tested interface.

**Further reading**
- [Scikit-learn model persistence](https://scikit-learn.org/stable/model_persistence.html)
- [FastAPI testing](https://fastapi.tiangolo.com/tutorial/testing/)
