# Machine Learning – Daily Task Update
## Day 40: Building and Testing ML APIs

An API lets another application request predictions from a model through a defined interface. A reliable prediction endpoint validates its inputs, applies the same saved preprocessing used in training and returns a clear response.

### 1. HTTP and API Basics

An API route has a method and a path. **GET** is commonly used to retrieve information; **POST** is commonly used to submit a request body such as prediction features. JSON is a common format for request and response data.

A health-check endpoint reports whether the service is available. A prediction endpoint should validate required fields and data types before calling the model. Use meaningful HTTP status codes for success and invalid requests, and avoid exposing stack traces or sensitive details in error messages.

### 2. Minimal FastAPI Shape

~~~python
from fastapi import FastAPI
from pydantic import BaseModel, Field
import joblib

app = FastAPI(title="ML Prediction API")
model = joblib.load("model_pipeline.joblib")

class PredictionInput(BaseModel):
    age: int = Field(ge=0)
    income: float = Field(ge=0)
    region: str

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/predict")
def predict(payload: PredictionInput):
    row = payload.model_dump()
    prediction = model.predict([row])[0]
    return {"prediction": str(prediction)}
~~~

The example assumes the saved pipeline expects those exact feature names and supports dictionary-like rows. Adapt the schema and response to the actual model. Do not accept arbitrary code, file paths or unbounded payloads from callers.

### 3. Testing and Basic Security

Test valid requests, missing fields, incorrect types and values outside allowed ranges. Check that the service loads the same model artifact used in evaluation. Protect sensitive endpoints with authentication and rate limits when appropriate, keep secrets out of source code, and log request metadata without recording unnecessary personal data.

### Practice task

Build a FastAPI or Flask service with a health endpoint and prediction endpoint. Load a trained pipeline, validate a JSON request and test successful, invalid and missing inputs. Document the endpoint format and response behavior.

**Practical objective:** Serve predictions behind a validated API and test the full request-to-prediction flow.

**Further reading**
- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic models](https://docs.pydantic.dev/latest/concepts/models/)
