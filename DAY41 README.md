# Machine Learning – Daily Task Update
## Day 41: Deployment, Docker and MLOps Fundamentals

A model in production is part of a service that receives data, returns predictions and must be monitored. **MLOps** applies engineering practices to make that lifecycle repeatable and maintainable.

### 1. Environments and Configuration

Keep dependencies declared and use compatible versions for development, testing and deployment. Store configuration separately from code, and keep credentials in a secrets manager or protected environment variables. Never commit API keys or passwords.

A deployment package should identify the model artifact, preprocessing, expected input schema, dependency versions and model version. Test that the packaged service behaves like the evaluated workflow.

### 2. Docker and CI/CD

A **Docker image** bundles an application and its environment. A **container** is a running instance of an image. A Dockerfile describes how to build the image. Containers can reduce differences between machines, but do not automatically provide security or reliable operations.

**CI/CD** automates checks and delivery steps. A practical pipeline may run formatting, unit tests, data/schema checks and integration tests before an image is published or deployed.

~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py model_pipeline.joblib ./
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
~~~

This is a learning example. Production images need reviewed dependency pins, non-root execution, secret handling and security scanning.

### 3. Monitoring and Drift

- **Data drift** means input-data distributions have changed.
- **Concept drift** means the relationship between inputs and the target has changed.

Monitor service health, latency, errors, input schema, prediction distributions and delayed model outcomes when labels become available. A change in input statistics does not automatically mean model quality has fallen, but it can trigger investigation.

Plan how to compare a new model with the current one, stage rollout, monitor results and roll back if a release causes problems. Retraining should use validated data and evaluation, not happen automatically just because a drift metric moved.

### Practice task

Prepare a prediction API for deployment. Create dependency and configuration files, write a Dockerfile if available, run the service locally or in a container, and document monitoring signals, retraining checks and rollback steps.

**Practical objective:** Package an ML service and describe the operational checks needed after deployment.

**Further reading**
- [Docker getting started](https://docs.docker.com/get-started/)
- [FastAPI in containers](https://fastapi.tiangolo.com/deployment/docker/)
