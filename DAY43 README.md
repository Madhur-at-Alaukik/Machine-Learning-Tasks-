# Machine Learning – Daily Task Update
## Day 43: Capstone Planning, EDA and Baseline Model

A capstone project begins with a clear decision or question, not with an algorithm. Define the prediction task and its limits before building a model.

### 1. Write a Problem Statement

Document:
- The practical objective and who will use the result.
- What one row represents and when the prediction is made.
- The target and how it is defined.
- Features available at that prediction time.
- The metric that represents useful performance.
- Data, privacy, fairness and operational constraints.

Check that the target is measurable and that labels are available for evaluation. Avoid features that are only known after the outcome.

### 2. Select and Document Data

Record the data source, date range, row and feature counts, collection process, licensing or usage conditions and known limitations. Inspect data types, missing values, duplicates, distributions and relationships with the target. Support conclusions with summary statistics and clearly labeled visualizations.

Cleaning and preprocessing decisions should be justified. Keep a record of transformations and use a split strategy appropriate for repeated entities, time or class imbalance.

### 3. Build a Baseline

A baseline gives a reference for whether a candidate model adds value. For classification, try a simple majority-class model; for regression, try a mean or median predictor learned from training data. Evaluate it with the same validation approach and metric planned for the project.

~~~text
Project brief
1. Problem and intended user:
2. Prediction unit and time of prediction:
3. Target definition:
4. Available features:
5. Dataset source and limitations:
6. Split and success metric:
7. Baseline result:
8. Ethical and operational considerations:
~~~

Do not claim success from a score without saying which data and metric produced it. Identify what the baseline fails to capture and what evidence is needed next.

### Practice task

Select an approved capstone dataset, write a project proposal, perform initial EDA, define features and target, choose a metric, and record a baseline. List at least two dataset limitations and one responsible-AI risk.

**Practical objective:** Produce a defensible project proposal, initial data analysis and baseline results before model comparison.

**Further reading**
- [Scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Dataset loading utilities](https://scikit-learn.org/stable/datasets.html)
