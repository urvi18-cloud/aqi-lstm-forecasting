Overview
This project builds a Long Short-Term Memory (LSTM) deep learning model to forecast Air Quality Index (AQI) trends for Ahmedabad, using time-series air quality data from the Central Pollution Control Board (CPCB) spanning 2018–2024. It was completed independently as a college research assignment, from raw data through final model evaluation.

Motivation
Air quality directly impacts public health, and reliable forecasting can support early warnings and better planning. This project explores how well a sequential deep learning model can capture pollution trend patterns over multi-year time-series data.

Data

Source: CPCB (Central Pollution Control Board) air quality data
Scope: Ahmedabad, 2018–2024
Preprocessing: handled missing values, normalized pollutant concentrations, and structured the data for sequential model input

Approach

Built and trained an LSTM model in Python using TensorFlow/Keras
Designed the pipeline end-to-end: data cleaning → preprocessing → model training → evaluation
Evaluated performance using RMSE and MAE

Results

RMSE: 22.85
MAE: 31.35
The model captures pollution trend patterns over time across the multi-year dataset

Tools/Tech Stack
Python, TensorFlow, Keras, Pandas, NumPy

Report
A full write-up of the methodology and findings is included: [https://github.com/urvi18-cloud/aqi-lstm-forecasting/blob/main/AQI%20REPORT.pdf]

Author
Urvi Shethiya — LinkedIn
