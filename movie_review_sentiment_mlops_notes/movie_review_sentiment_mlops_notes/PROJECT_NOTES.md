# Project Notes — Movie Review Sentiment Analysis MLOps

## 1. Problem statement
Movie reviews are text and can express positive or negative opinions. The project builds a binary text-classification workflow that accepts a review and predicts its sentiment.

**Target encoding used in the pipeline**
- Negative → `0`
- Positive → `1`

## 2. Data ingestion and preparation
The ingestion module reads parameters from `params.yaml`, loads a CSV dataset from a raw GitHub URL, filters to the two supported sentiment labels, maps the labels to numeric values, and performs a train/test split with a configured test size and `random_state=42`. It writes raw train/test CSV files under `data/raw/`.

The source also contains S3 and SQL Server connection utilities. In the supplied ingestion code, the S3 call is commented out, so the active path shown is the GitHub-hosted CSV.

## 3. Text preprocessing
The pipeline uses NLTK's English stop-word list and WordNet lemmatizer. Its cleaning operations include:
1. Convert text to lowercase.
2. Remove URLs.
3. Remove numeric characters.
4. Replace punctuation with spaces.
5. Normalize repeated whitespace.
6. Remove English stop words.
7. Lemmatize tokens.

Processed train/test files are written under `data/interim/`. The Flask application contains a corresponding normalization function so inference text is cleaned before vectorization.

**Why this matters:** training and inference must apply compatible preprocessing. If the transformations differ, the vectorizer may receive text in a different form from the training data.

## 4. Feature engineering
The main pipeline uses `CountVectorizer` (Bag-of-Words) with `max_features` loaded from configuration. The vectorizer is fitted on training reviews and then used to transform test reviews. It is serialized to `models/vectorizer.pkl`; feature tables are saved under `data/processed/`.

The notebooks additionally investigate TF-IDF as an alternative representation.

## 5. Model training
The main model-building module trains scikit-learn Logistic Regression with:
- `C=1`
- `solver='liblinear'`
- `penalty='l2'`

The trained estimator is saved to `models/model.pkl`.

The notebook experiment suite compares vectorizers and several candidate algorithms. A separate Logistic Regression hyperparameter experiment uses `GridSearchCV`, five-fold cross-validation, F1 scoring, and a parameter grid over `C` values `[0.1, 1, 10]`, `l1`/`l2` penalties, and the `liblinear` solver.

## 6. Evaluation and experiment tracking
The evaluation module loads the saved model and test features, then computes:
- Accuracy
- Precision
- Recall
- ROC-AUC

It writes metrics to `reports/metrics.json`. It logs model parameters, metrics, and the model artifact to MLflow. It also writes `reports/experiment_info.json` with the MLflow run ID and model artifact path.

The notebooks log experiment runs to DagsHub-hosted MLflow. This allows runs and their metrics/parameters/artifacts to be inspected centrally.

## 7. Model registry and promotion
The registration module reads `reports/experiment_info.json`, builds a model URI from the MLflow run ID and artifact path, registers it under `my_model`, and transitions the registered version to Staging.

The promotion function:
- Finds the latest version in Staging.
- Archives currently Production versions.
- Transitions the Staging version to Production.

This is a controlled model lifecycle step: training/evaluation and production promotion are separate operations.

## 8. Inference application
The Flask application provides:
- `/` — renders the review input page.
- `/predict` — accepts review text, normalizes it, transforms it using the saved vectorizer, calls the loaded MLflow model, and displays the result.
- `/metrics` — exposes custom Prometheus metrics.

The HTML page displays “Positive Sentiment” for prediction `1` and “Negative Sentiment” otherwise.

## 9. Monitoring instrumentation
The Flask app defines three custom metrics:
- `app_request_count`: request count labelled by HTTP method and endpoint.
- `app_request_latency_seconds`: request latency histogram labelled by endpoint.
- `model_prediction_count`: prediction count labelled by predicted class.

These are exposed through `/metrics`. The supplied code instruments the Flask process; an external Prometheus server must be configured to scrape the endpoint for time-series monitoring.

## 10. Logging and connections
The project logger uses file and console handlers with log rotation (5 MB maximum file size and three backups). Connection helpers include:
- An S3 helper using boto3 to read a CSV object into a pandas DataFrame.
- A SQL Server helper that reads connection settings from a configuration file and executes a query.

The existence of these helpers should not be confused with proof that they are part of the active pipeline run.

## 11. Key engineering considerations
- Keep the preprocessing steps consistent between training and inference.
- Keep the exact vectorizer used during training with the corresponding model version.
- Validate a candidate model before moving it to Production.
- Keep tokens in environment variables/secrets, never in source control.
- Confirm that the model registry reference used by Flask matches the registry configuration. The app uses `models:/my_model@champion`; the promotion function shown transitions stages but does not set the `champion` alias.
- Check that the model input columns and vectorizer output dimensions match. The Flask app constructs a DataFrame with numeric string column names; ensure the logged model expects this same schema.
- Add automated tests for the full preprocessing → vectorization → prediction path.

## 12. What to say in a recruiter discussion
“I built a binary movie-review sentiment classifier and organized it as an MLOps workflow. I prepared and cleaned the review data, converted text into Bag-of-Words features, trained a Logistic Regression model, and evaluated it with classification metrics. I used MLflow with DagsHub to track experiments and artifacts, added model registration and promotion steps, and created a Flask interface for inference. I also instrumented the service with Prometheus counters and latency metrics.”

Be precise about which parts are implemented in the code you can demonstrate. Do not claim a Kubernetes deployment, automated CI/CD, or a live Prometheus/Grafana stack unless you can show the corresponding configuration and running setup.
