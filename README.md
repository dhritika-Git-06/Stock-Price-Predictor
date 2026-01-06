📈 Stock Price Predictor (Machine Learning & LSTM)
Project Overview

This project predicts the next-day closing price of a stock using historical price data and technical indicators.
It compares a baseline linear regression model with a deep learning LSTM model to capture temporal patterns in stock prices.

⚠️ This project is for educational purposes only and is not intended for real trading or financial advice.

Dataset

Historical stock price data in CSV format

Columns used include:

Date

Open

High

Low

Close

Volume

Feature Engineering

The following technical indicators were created:

Close Price

Moving Average (MA-10, MA-20)

Exponential Moving Average (EMA-10)

Volatility (Rolling Standard Deviation)

Missing values created by rolling windows were handled by dropping initial rows.

Models Used
1. Linear Regression (Baseline)

Used as a benchmark model

Trained on scaled technical indicators

Helps evaluate whether complex models are justified

2. LSTM (Long Short-Term Memory)

Designed for time-series data

Uses sliding windows of past observations

Captures temporal dependencies better than linear models

Model Evaluation

Evaluation Metric: Mean Absolute Error (MAE)

Linear Regression provides a baseline error

LSTM shows improved ability to follow price trends over time

Exact performance depends on market behavior and data period.

Project Structure
Stock-Price-Predictor/
│
├── data/
│   └── stock_data.csv
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_linear_model.ipynb
│   └── 04_lstm_model.ipynb
│
├── models/
│   ├── linear_model.pkl
│   ├── scaler.pkl
│   └── lstm_stock_model.h5
│
├── requirements.txt
└── README.md

Technologies Used

Python

Pandas, NumPy

Matplotlib

Scikit-learn

TensorFlow / Keras

Joblib

Key Learnings

Importance of feature engineering in financial data

Difference between regression and sequence models

Handling time-series data without data leakage

Model comparison and honest evaluation

Limitations

Stock markets are noisy and non-stationary

No external factors (news, macroeconomics) are included

Not suitable for live trading systems

Future Improvements

Stock movement classification (Up / Down)

Risk-adjusted metrics

Incorporating volume-based indicators

Advanced architectures (GRU, Attention)

Author

Dhritika Sahu