# Runbook and Troubleshooting

## Before running
- Work from the repository root unless a script specifies otherwise.
- Install the dependencies from the project's dependency files.
- Confirm expected folders exist: `data/raw`, `data/interim`, `data/processed`, `models`, and `reports`.
- Set `CAPSTONE_TEST` securely in the environment.
- Confirm `params.yaml` contains the paths and feature settings expected by the pipeline.

## Pipeline sequence
Run the stages in order:
1. `src.data.data_ingestion`
2. `src.data.data_preprocessing`
3. `src.features.feature_engineering`
4. `src.model.model_building`
5. `src.model.model_evaluation`
6. `src.model.register_model`
7. Review the staged model, then run `src.model.promote_model` when approved.

Use the exact commands and entry points in your checkout; module execution assumes the package is importable from the repository root.

## Flask service
Start the app with:
```bash
python flask_app/app.py
```
Visit `http://localhost:5000`. Submit a review to `/predict`. Check `/metrics` to see the custom metric exposition.

## Troubleshooting checklist
| Symptom | Checks |
|---|---|
| `CAPSTONE_TEST` missing | Set the environment variable in the same shell/process that launches the script. |
| MLflow cannot load model | Check DagsHub credentials, tracking URI, registered model name/version, and registry alias/stage. |
| `champion` alias not found | The Flask URI uses `models:/my_model@champion`; verify the alias exists or update the URI to the registry reference you actually maintain. |
| Vectorizer file missing | Run feature engineering and verify `models/vectorizer.pkl` exists in the app's working directory. |
| Feature dimension/schema error | Confirm the same vectorizer artifact and feature-column schema are used by training and serving. |
| NLTK resource error | Ensure required `stopwords` and `wordnet` corpora are available in the runtime environment. |
| Data file not found | Check working directory, `params.yaml`, raw-data URL, and expected output directories. |
| Metrics endpoint empty | Send requests to the app and confirm `/metrics` is served from the same Flask process. |

## Security reminders
- Never paste tokens into code or commit them.
- Use environment variables or a deployment secret manager.
- Avoid running Flask with `debug=True` in production. The supplied app currently enables debug mode in its `app.run` block; change this for a production deployment.
