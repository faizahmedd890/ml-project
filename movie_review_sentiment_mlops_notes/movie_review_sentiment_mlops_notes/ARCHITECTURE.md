# Architecture

```mermaid
flowchart TD
    A[CSV movie reviews] --> B[Data ingestion]
    B --> C[Label filtering and train/test split]
    C --> D[Text preprocessing]
    D --> E[CountVectorizer / BoW]
    E --> F[Logistic Regression training]
    F --> G[Evaluation metrics]
    G --> H[MLflow tracking via DagsHub]
    H --> I[MLflow Model Registry]
    I --> J[Staging]
    J --> K[Promotion to Production]
    K --> L[Flask inference application]
    L --> M[Prometheus metrics endpoint]
```

## Main data path
`review text → normalized text → BoW feature vector → Logistic Regression → binary sentiment`

## Operational path
`training run → metrics/artifacts → registry version → validation/promotion → Flask serving`

## Monitoring path
Flask records request counts, request latency, and prediction counts in a custom Prometheus registry and exposes them through `/metrics`.
