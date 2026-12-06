# Customer Churn Prediction Pipeline

End-to-end supervised ML project: clean data -> engineer features -> train and tune
three classifiers -> pick the model with the best *business* value -> serve it with FastAPI.

## Quick start
```bash
pip install -r requirements.txt
export PYTHONPATH=src                 # Windows PowerShell: $env:PYTHONPATH="src"
python -m churn.generate_data         # skip if you place the IBM Telco CSV at data/telco_churn.csv
python -m churn.train                 # trains, tunes, evaluates, saves models/churn_model.joblib
pytest -q                             # unit + API tests
uvicorn churn.app:app --reload        # interactive docs: http://127.0.0.1:8000/docs
```

## Example request
```bash
curl -X POST http://127.0.0.1:8000/predict -H "Content-Type: application/json" -d '{
 "gender":"Female","SeniorCitizen":0,"Partner":"No","Dependents":"No","tenure":3,
 "PhoneService":"Yes","MultipleLines":"No","InternetService":"Fiber optic",
 "OnlineSecurity":"No","OnlineBackup":"No","DeviceProtection":"No","TechSupport":"No",
 "StreamingTV":"Yes","StreamingMovies":"Yes","Contract":"Month-to-month",
 "PaperlessBilling":"Yes","PaymentMethod":"Electronic check",
 "MonthlyCharges":95.5,"TotalCharges":280.0}'
```

## Layout
```
src/churn/  config.py  data.py  features.py  pipeline.py  business.py
            train.py   service.py  app.py  generate_data.py
tests/      test_pipeline.py  test_api.py
models/     churn_model.joblib          reports/  metrics.json, figures/
```
