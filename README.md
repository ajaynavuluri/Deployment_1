# Breast Cancer Prediction Deployment Demo

A minimal Streamlit deployment prototype for a saved breast-cancer
classification model. The app accepts ten numeric tumour-measurement features,
scales them with a saved scaler, and displays a benign or malignant class
prediction.

## Run locally

Install Python 3, create and activate a virtual environment, then install the
dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r Requirements.txt
```

Launch the Streamlit app:

```powershell
streamlit run app.py
```

Open the local URL Streamlit prints (typically `http://localhost:8501`). The
app expects `model.pkl` and `scaler.pkl` beside `app.py`.

## Inputs and output

The form requests worst/mean perimeter, area, radius, concave-point and
concavity measurements, plus area standard error. The saved scaler transforms
the values before the model predicts. The interface displays **Benign** or
**Malignant**.

## Important medical disclaimer

This is an educational deployment example, not a medical device or a validated
diagnostic tool. Do not use its output for healthcare decisions. Consult a
qualified healthcare professional. No training or clinical-validation
workflow is included in this repository.

Only load trusted model and scaler files; Python pickle/joblib artifacts can
execute code when loaded.
