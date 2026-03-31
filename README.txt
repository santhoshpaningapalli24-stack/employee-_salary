# Smart Employee Salary Classifier

## Description
Streamlit app to predict if an employee's annual salary exceeds $50K using a trained ML model. Features include single and batch predictions.

## Requirements
- Python 3.8+
- Streamlit: `pip install streamlit`
- Pandas: `pip install pandas`
- Joblib: `pip install joblib`
- Trained model: Place "bestmodel.pkl" in the same directory.

## Usage
1. Run `streamlit run app.py`.
2. Use sidebar for single predictions or upload CSV for batch.
3. Download predicted CSV with "PredictedClass" column.

## Input Features
- age (18-65)
- education (e.g., Bachelors, HS-grad)
- occupation (e.g., Tech-support, Sales)
- workclass (e.g., Private, Federal-gov)
- hours-per-week (1-80)
- experience (0-40 years)

## Model
Trained on employee data (likely Adult UCI dataset). Prediction: >50K or <=50K.