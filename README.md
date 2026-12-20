# Asthma Risk Prediction App

A Streamlit app that estimates asthma risk (high/low) from patient details entered in a form, using a trained **Random Forest** classifier (scikit-learn).

## How it works

- The trained model (`asthma_disease_rf_optimized.pkl`) is downloaded on first run and loaded with `joblib`
- The input form is generated from the model's expected feature list, so fields always match the training schema
- On prediction, the app shows the risk class with the model's confidence (`predict_proba`) and general health-maintenance suggestions

## How to run

```bash
pip install -r requirements.txt
streamlit run app_ultra.py
```

## Repository contents

| File | Purpose |
|---|---|
| `app_ultra.py` | Streamlit UI, model loading and prediction logic |
| `requirements.txt` | Python dependencies |

## Limitations & next steps

- **Educational project only — not a medical device and not a substitute for professional medical advice or diagnosis.**
- Dataset source, size, feature definitions and held-out evaluation metrics (accuracy, precision/recall, ROC-AUC) are not yet documented in this repository; adding them is essential before any clinical interpretation.
- Planned: data dictionary, evaluation report with class-imbalance handling, calibration analysis, and model interpretability (feature importances / SHAP).

## Author

Ayush Kumar Jha — BS Computer Science & Data Analytics, IIT Patna (Class of 2028).
