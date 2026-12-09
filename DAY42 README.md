# Machine Learning – Daily Task Update
## Day 42: Responsible AI, Fairness and ML Security

A model can be technically accurate and still cause harm if its data, errors or use are inappropriate. Responsible ML includes checking who is represented, who bears the errors and how systems can fail or be misused.

### 1. Dataset Bias and Representation

Historical data reflects past collection and decisions. Groups may be underrepresented, labels may be inconsistent, or some outcomes may be measured more accurately than others. Inspect coverage, missingness and label quality. Document what populations and conditions the data does and does not represent.

### 2. Evaluate Across Groups

Overall performance can hide differences between groups. Where appropriate and lawful, compare data coverage and metrics such as recall, false-positive rate and calibration across relevant groups. Interpret differences with sample sizes and uncertainty; small groups can produce unstable estimates.

Fairness metrics can conflict, and no single metric resolves every value judgment. Involve affected stakeholders, document the chosen objective and keep human review for consequential decisions.

### 3. Privacy and Security

Collect only information needed for the task and protect sensitive data through access controls, retention limits and approved processing. Consider whether outputs could reveal information about individuals.

Security risks include data poisoning (malicious or corrupted training examples), adversarial inputs designed to change predictions, exposed model endpoints and unsafe handling of user-provided data. Validate inputs, limit access, monitor abuse and maintain an incident response plan.

### 4. Transparency and Oversight

Explain the intended use, known limitations, data sources, evaluation results and conditions where predictions should not be trusted. Model explanations can help inspect behavior but do not prove causality or fairness. Assign responsibility for reviewing alerts and correcting harmful outcomes.

### Practice task

Review a dataset for missing or underrepresented groups. Where data permits, compare model performance across appropriate groups. Identify privacy, security and misuse risks, then write a short risk-and-mitigation report that includes human oversight.

**Practical objective:** Identify fairness, privacy and security concerns and propose mitigations grounded in the model's intended use.

**Further reading**
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Google Responsible AI practices](https://ai.google/responsibility/responsible-ai-practices/)
