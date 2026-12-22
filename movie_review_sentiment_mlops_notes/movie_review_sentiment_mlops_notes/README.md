# Movie Review Sentiment Analysis — MLOps Project

## Overview
This project classifies a movie review as **positive (1)** or **negative (0)** using natural-language preprocessing, Bag-of-Words (BoW) features, and Logistic Regression. The repository also contains exploratory experiments comparing text vectorizers and classifiers, MLflow experiment tracking through DagsHub, model registration/promotion code, and a Flask prediction interface with custom Prometheus metrics.

## What the project demonstrates
- Text cleaning: lowercasing, URL/number/punctuation removal, stop-word removal, and WordNet lemmatization.
- Dataset preparation and train/test splitting.
- BoW feature extraction with a persisted vectorizer.
- Logistic Regression model training and evaluation.
- Experiment tracking and model artifact logging with MLflow/DagsHub.
- Model registration and lifecycle-management code.
- Flask-based inference UI.
- Custom Prometheus counters and latency histograms.

## High-level workflow
1. **Ingest** the review dataset from a configured raw GitHub CSV URL.
2. **Prepare** the data by retaining positive/negative labels, mapping them to 1/0, and splitting train/test data.
3. **Preprocess** review text and save processed train/test files.
4. **Vectorize** reviews with CountVectorizer (BoW); save the vectorizer and feature datasets.
5. **Train** Logistic Regression and save the fitted estimator.
6. **Evaluate** on held-out test data; write metrics and experiment metadata, and log model/metrics/parameters to MLflow.
7. **Register** the logged model in the MLflow Model Registry and move the version to Staging.
8. **Promote** a Staging version and archive the existing Production version using the promotion script.
9. **Serve** predictions through Flask; the app loads the registered model and saved vectorizer.
10. **Monitor** request count, request latency, and prediction count through `/metrics`.

## Repository components
The supplied code shows these main areas:

| Area | Responsibility |
|---|---|
| `notebooks/` | Dataset files and experiments comparing BoW/TF-IDF and candidate algorithms |
| `src/connections/` | S3 and SQL Server connection helpers |
| `src/data/` | Data ingestion and text preprocessing |
| `src/features/` | BoW feature engineering |
| `src/model/` | Model building, evaluation, registration, and promotion |
| `src/logger/` | File and console logging with rotation |
| `flask_app/` | Web interface, inference endpoint, model loading, and Prometheus metrics |
| `models/` | Serialized model/vectorizer artifacts |
| `reports/` | Evaluation metrics and experiment metadata |

## Technology
Python, pandas, NumPy, scikit-learn, NLTK, MLflow, DagsHub, Flask, Prometheus client, pickle, and boto3 (connection helper).

## Setup
Use a Python environment compatible with the dependency versions in `flask_app/requirements.txt` and the project's other dependency/configuration files.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r flask_app/requirements.txt
```

The pipeline also references project configuration such as `params.yaml`; install any additional dependencies declared by the repository's root requirements or environment file.

## Credentials
The MLflow/DagsHub integration reads the `CAPSTONE_TEST` environment variable and uses it for the MLflow tracking username/password. Set this variable in your local environment or deployment secret manager. **Do not commit access tokens or credentials to Git.**

Example (PowerShell):
```powershell
$env:CAPSTONE_TEST = "your_dagshub_token"
```
Example (macOS/Linux):
```bash
export CAPSTONE_TEST="your_dagshub_token"
```

## Running the pipeline
The supplied source separates pipeline stages into scripts. Run them in dependency order, after checking each script's entry point and configured paths:

```bash
python -m src.data.data_ingestion
python -m src.data.data_preprocessing
python -m src.features.feature_engineering
python -m src.model.model_building
python -m src.model.model_evaluation
python -m src.model.register_model
```

Promotion is a separate lifecycle action and should only be run after validating the staged version:
```bash
python -m src.model.promote_model
```

These commands reflect the module names visible in the supplied project structure. Confirm the exact working directory and `params.yaml` paths in your checkout before running.

## Running the Flask application
The Flask app is in `flask_app/app.py`. It expects the model registry entry and `models/vectorizer.pkl` to be available, and it requires `CAPSTONE_TEST` for DagsHub access.

```bash
python flask_app/app.py
```

Open `http://localhost:5000`, enter a review, and submit it. The `/predict` route returns the predicted class, and `/metrics` exposes the custom Prometheus metrics.

## Important implementation notes
- The main pipeline shown uses CountVectorizer/BoW and Logistic Regression (`C=1`, `solver='liblinear'`, `penalty='l2'`).
- Notebook experiments explore BoW vs TF-IDF and multiple algorithms, including Logistic Regression, Multinomial Naive Bayes, XGBoost, Random Forest, and Gradient Boosting. A separate Logistic Regression experiment uses GridSearchCV.
- The Flask app loads `models:/my_model@champion`, while the supplied promotion function transitions model versions between Staging and Production. The provided promotion function does not itself show an assignment of the `champion` alias. Verify that this alias is configured in the registry, or align the serving URI with the registry workflow you actually use.
- The S3 and SQL Server helpers are present, but the ingestion script excerpt uses a raw GitHub CSV URL; the S3 read is commented out. Do not describe S3/SQL Server as active ingestion paths unless you enable and validate them.
- The supplied code supports a Flask service and Prometheus instrumentation. It does not, by itself, establish a complete Docker/Kubernetes deployment or CI/CD workflow. Add those details only if you have corresponding deployment/configuration files.

## Evaluation
The evaluation script computes accuracy, precision, recall, and ROC-AUC and writes `reports/metrics.json`. The notebook experiments also calculate F1 score. Report actual metric values from your latest validated MLflow run; do not use a sample notebook output as the final model's performance unless it is the same run/model.

## Future improvements
- Add automated tests for preprocessing, feature compatibility, and prediction routes.
- Add model/data validation and a reproducible pipeline entry point.
- Record the vectorizer and model together as a versioned inference artifact.
- Add explicit model alias management or consistently use registry stages.
- Add input validation, empty-review handling, and structured error responses.
- Configure Prometheus scraping and dashboards/alerts in the deployment environment.
- Add CI checks and deployment automation if those are part of the intended production workflow.
