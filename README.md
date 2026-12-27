# FerroVision – Industrial Predictive Maintenance

## Project Overview
FerroVision is a machine learning and deep learning-based application designed for industrial predictive maintenance. It combines Remaining Useful Life (RUL) prediction and casting defect classification in one Streamlit application.

## Features

### 1. Exploratory Data Analysis (EDA)
- Turbofan sensor data analysis.
- Remaining Useful Life distribution.
- Sensor trend analysis.
- Casting image class distribution.
- Sample Normal and Defective images.
- Model performance comparison charts.

### 2. RUL Prediction
- Predicts the Remaining Useful Life of turbofan engines.
- Uses an Artificial Neural Network (ANN).
- Includes RNN and LSTM model performance comparisons.

### 3. Casting Image Classification
- Classifies casting images as Normal or Defective.
- Uses a trained MobileNet model.
- Displays prediction results and confidence.
- Compares CNN, VGG16 and MobileNet performance.

## Technologies Used
- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Plotly Express
- Matplotlib

## Project Structure

```text
FerroVision/
│
├── app.py
├── models/
│   ├── ann_model.keras
│   ├── scaler.pkl
│   ├── feature_columns.pkl
│   └── best_mobilenet_model.keras
│
├── Turbofans/
│   └── Regression_dataset/
│       ├── train_data.csv
│       └── test_data.csv
│
└── Dataset/
    ├── train/
    │   ├── normal/
    │   └── defective/
    └── test/
        ├── normal/
        └── defective/
```

## How to Run

1. Install the required libraries.

```bash
pip install streamlit pandas numpy scikit-learn tensorflow plotly matplotlib pillow
```

2. Navigate to the project folder.

3. Run the Streamlit application.

```bash
streamlit run app.py
```

## Model Performance

The project evaluates multiple models:

- **Regression:** ANN, RNN and LSTM.
- **Classification:** CNN, VGG16 and MobileNet.

Performance is compared using appropriate regression and classification metrics.

## Application Output
The application provides interactive visualizations, RUL predictions, casting defect classification and model performance comparisons.

## Objective
To demonstrate how machine learning and deep learning can support predictive maintenance and automated quality inspection in industrial environments.
