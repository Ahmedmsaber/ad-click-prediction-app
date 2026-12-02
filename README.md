# Ad Click Prediction

A machine learning project that predicts whether a user will click on an online advertisement, based on demographic and behavioral features — with an XGBoost model, a full analysis notebook, and an interactive Streamlit app.

## Overview

The notebook (`ad-click-prediction-95.ipynb`) walks through the complete workflow: data exploration, feature engineering, model training with hyperparameter tuning, and evaluation. The trained model is saved as `ad_click_model.pkl` and served by a small Streamlit app (`app.py`) for interactive predictions.

**Input features** (as used by the app): age, gender, device type, ad position, browsing history, and time of day.

**Approach** (from the notebook):

- Preprocessing with a scikit-learn pipeline — one-hot encoding for categorical features
- **XGBoost classifier** (`XGBClassifier`), tuned with `GridSearchCV` (5-fold cross-validation, accuracy scoring)
- 80/20 train/test split — the notebook reports **≈95% accuracy** on the held-out test set

## Tech stack

- Python 3 — pandas, NumPy
- scikit-learn, XGBoost — model building and tuning
- Matplotlib, Seaborn — visualization
- Streamlit, joblib — interactive app and model loading

## Project structure

```
├── ad-click-prediction-95.ipynb   # EDA, feature engineering, training, evaluation
├── app.py                         # Streamlit prediction app
├── ad_click_model.pkl             # Trained model (joblib)
├── requirements.txt               # Notebook dependencies
└── _Analysis Brainstorm Presentation (7).pptx   # Project presentation slides
```

## Run the notebook

```bash
git clone https://github.com/Ahmedmsaber/ad-click-prediction-app.git
cd ad-click-prediction-app
pip install -r requirements.txt
jupyter notebook ad-click-prediction-95.ipynb
```

## Run the Streamlit app

The app additionally requires Streamlit:

```bash
pip install streamlit
streamlit run app.py
```

Set the user features in the sidebar-style form and click **Predict** to see whether the model predicts a click.
