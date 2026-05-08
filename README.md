⛽ Petrol Price Prediction using Data Mining
📌 Project Overview
This project applies data mining and forecasting techniques to predict petrol prices across Indian cities. By analyzing historical fuel price data, the goal is to identify trends, build predictive models, and support decision‑making for consumers, policymakers, and businesses.

📊 Dataset
Source: Historical petrol and diesel prices dataset (India)

Attributes:

City/Region

Petrol price (₹/L)

Diesel price (₹/L)

Date of record

Target: Forecast future petrol prices

🔍 Methodology
Data Preprocessing:

Removed currency symbols and converted prices to numeric format.

Handled missing values and ensured chronological order.

Exploratory Data Analysis (EDA):

Distribution of petrol and diesel prices across cities.

Top 10 cities with highest petrol prices.

Trend visualization for selected regions (e.g., Delhi Shahdara).

Forecasting Models:

ARIMA (AutoRegressive Integrated Moving Average) for time series forecasting.

LSTM (Long Short‑Term Memory neural networks) for deep learning prediction.

Evaluation Metrics:

RMSE (Root Mean Squared Error)

MAE (Mean Absolute Error)

Visual comparison of actual vs predicted prices

📈 Results
ARIMA provided reliable short‑term forecasts for city‑specific petrol prices.

LSTM captured long‑term dependencies and produced smoother predictions.

Forecasts showed consistent upward trends with seasonal fluctuations.

💡 Insights
Petrol prices vary significantly across cities, with metro regions often showing higher costs.

Long‑term forecasting highlights the impact of global oil prices and local taxation.

Combining ARIMA and LSTM provides a balanced approach to short‑term accuracy and long‑term trend capture.

🎯 Applications
Consumer Awareness: Helps individuals anticipate fuel costs.

Policy Analysis: Supports government and industry in understanding price dynamics.

Academic Use: Demonstrates practical application of time series forecasting in data mining.

🚀 How to Run
Clone the repository.

Install dependencies:

bash
pip install -r requirements.txt
Run the notebook:

bash
jupyter notebook Petrol_Price_Prediction.ipynb
