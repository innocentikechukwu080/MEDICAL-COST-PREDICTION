# 💊 Medical Cost Prediction

An end-to-end machine learning project for predicting individual medical insurance charges from demographic, lifestyle, and health-related characteristics.

## Final Model

The selected model is a **Tuned Random Forest Regressor**.

It was selected after evaluating:

- Multiple Linear Regression
- Polynomial Regression
- Random Forest Regression
- Tuned Random Forest Regression
- Log-transformed Linear Regression
- Log-transformed Polynomial Regression
- XGBoost

Model selection considered **MAE, RMSE, and R²**, together with 5-fold cross-validation.

### Final Performance

| Metric | Test Set | 5-Fold CV |
|---|---:|---:|
| MAE | 2,551.81 | 2,650.42 |
| RMSE | 4,449.11 | 4,620.63 |
| R² | 0.8923 | 0.8411 |

## Features

The model uses:

- Age
- Sex
- BMI
- Children
- Smoker
- Region
- BMI × Smoker (`bmi_smoker`)

The `bmi_smoker` feature is recreated automatically by the Streamlit application.

## Project Structure

```text
medical-cost-prediction/
├── app.py
├── medical_cost_prediction_final_model.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

## Run Locally

### 1. Create a virtual environment (recommended)

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the Streamlit application

```bash
streamlit run app.py
```

The application will open in your browser.

## Deploy on Streamlit Community Cloud

1. Create a GitHub repository.
2. Upload all files in this project folder to the repository.
3. Go to Streamlit Community Cloud.
4. Connect your GitHub account.
5. Select the repository.
6. Select `app.py` as the main file.
7. Deploy the application.
8. Wait for the dependencies to install and the application to start.

The trained `.pkl` file must remain in the repository root beside `app.py`.

## Important Compatibility Note

The trained model was serialized with **scikit-learn 1.9.0**. The deployment environment therefore pins `scikit-learn==1.9.0` in `requirements.txt`.

Changing the scikit-learn version can cause model-loading compatibility problems.

## How the App Works

```text
User enters patient information
              ↓
Streamlit collects the inputs
              ↓
BMI × Smoker feature is recreated
              ↓
Saved preprocessing + Random Forest pipeline
              ↓
Prediction
              ↓
Estimated medical insurance charge
```

## Limitations

This model is a predictive demonstration, not a medical or financial decision-making system.

Its predictions are limited by the dataset, sample size, available features, and population represented by the training data.

The model predicts an estimated insurance charge; it does not determine an actual bill or guarantee a future insurance cost.

## Author

**Innocent Ikechukwu**

Data Analyst | Machine Learning Enthusiast | Visual Creator

---

### Suggested GitHub repository name

`medical-cost-prediction`

### Suggested repository description

> Machine learning project for predicting medical insurance charges using regression and ensemble models, with an interactive Streamlit deployment.
