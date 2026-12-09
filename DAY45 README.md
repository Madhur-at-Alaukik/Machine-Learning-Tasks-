# Machine Learning – Daily Task Update
## Day 45: Final Presentation, Technical Viva and Assessment

A final presentation should show that the project works, explain the evidence behind its choices and make its limitations clear. The goal is to communicate a complete workflow, not just display a high score.

### 1. Demonstrate the Project End to End

Show the problem statement, the input data format, preprocessing, model prediction and the result a user would see. Demonstrate representative examples, including at least one difficult or incorrect case. Explain how the repository can be set up and run.

### 2. Explain the Technical Decisions

Be ready to describe:
- The target and features, and why they are available at prediction time.
- Data cleaning, feature engineering and split strategy.
- The baseline and why the selected algorithm fits the task.
- Evaluation metrics and what the results mean.
- Error patterns, data limitations and responsible-AI considerations.
- How the model is saved, served and monitored.

Distinguish training performance from evaluation on unseen data. Do not describe correlation or feature importance as proof of causation.

### 3. Present Limitations and Next Steps

State which populations, time periods or inputs the model has not been validated on. Mention uncertainty, possible data or concept drift, privacy/security risks and operational constraints. Propose improvements that follow from observed errors instead of listing unrelated advanced methods.

~~~text
Suggested presentation
1. Problem and intended user
2. Data source, target and limitations
3. EDA and preprocessing
4. Baseline and model comparison
5. Evaluation and error analysis
6. Live or recorded end-to-end demonstration
7. Deployment, monitoring and risks
8. Next steps
~~~

### Technical viva practice

1. Explain the complete path from raw data to a prediction.
2. Why did you select the final algorithm and metric?
3. How did you avoid data leakage?
4. What errors does the model make, and who could be affected?
5. How would you detect degradation after deployment?
6. What would you improve with more data or time?

**Practical objective:** Present and defend the project workflow, results, limitations and operational plan.

**Further reading**
- [Scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
