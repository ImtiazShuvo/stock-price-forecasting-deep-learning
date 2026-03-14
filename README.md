# Stock Price Forecasting using Machine Learning and Deep Learning

Python | Machine Learning | Deep Learning | Time Series | TensorFlow | LSTM

This project explores **stock price forecasting** using machine learning and deep learning techniques.  

The goal is to predict the **future closing price of a stock one week ahead** using historical financial data.

The project compares different modeling approaches:

- Linear Regression (Baseline Model)
- Dense Neural Networks
- Long Short-Term Memory (LSTM) Networks

---

# Author

**Md Imtiaz Kamrul**  
PhD Student — Electrical & Computer Engineering  
The University of Alabama  

---

# Project Overview

Financial time series data often contains complex patterns and temporal dependencies.  
This project investigates how machine learning and deep learning models can be used to forecast stock prices using historical data.

The workflow includes:

- Feature selection using **SHAP values**
- Data preprocessing and normalization
- Baseline machine learning modeling
- Training neural network models
- Time-series forecasting with LSTM
- Model evaluation and visualization

---

# Dataset

The dataset is obtained from Kaggle:

https://www.kaggle.com/code/nikhilkohli/stock-prediction-using-linear-regression-starter/data

It includes historical data for multiple companies:

- AAPL
- AMZN
- FB
- GE
- GOOGL
- GS
- IBM
- JPM
- MSFT
- TSLA

Each dataset contains:

- Date
- Open price
- High price
- Low price
- Close price
- Volume
- Additional engineered features

---

# Methods

### Feature Selection

SHAP (SHapley Additive exPlanations) is used to identify the most important predictive features.

### Baseline Model

A Linear Regression model is used as a baseline predictor.

### Deep Learning Models

Two deep learning architectures are explored:

**Dense Neural Networks**

- Fully connected layers
- ReLU activation
- Dropout regularization

**LSTM Networks**

- Sequence-based time-series learning
- Sliding window feature sequences
- Temporal dependency modeling

---

# Model Evaluation

Models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

Prediction results are visualized by plotting:

- Actual stock price
- Forecasted stock price

---

# Results

Deep learning models, particularly **LSTM networks**, demonstrate improved ability to capture temporal patterns in stock price movements compared to simple regression models.

---



# Future Improvements

Possible future work includes:

- Hyperparameter optimization
- GRU or Transformer models
- Larger financial datasets
- Additional financial indicators
- Multi-stock forecasting models