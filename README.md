📈 Tesla Stock Price Prediction using SimpleRNN & LSTM
---
A Deep Learning project to forecast Tesla (TSLA) stock closing prices for 1-day, 5-day, and 10-day intervals using RNN-based architectures.

🚀 Project Overview
---
This project builds and compares two deep learning models — SimpleRNN and LSTM — to predict future Tesla stock prices using historical sequential data.

The workflow includes:

Data Loading & Cleaning

Data Preprocessing (Scaling, Sequence Creation)

Deep Learning Models (SimpleRNN, LSTM)

Multi-step Forecasting (1-day, 5-day, 10-day)

Model Evaluation (RMSE comparison)

Final Recommendations
---
📂 Repository Structure
├── data/
│   └── TSLA.csv
├── notebooks/
│   └── tesla_stock_prediction.ipynb
├── models/
│   ├── best_rnn_model.h5
│   └── best_lstm_model.h5
├── README.md
└── requirements.txt

🧹 1. Data Cleaning
---
Handled missing values

Converted Date column to datetime

Set Date as index

Removed unwanted columns if required

⚙️ 2. Data Preprocessing
---
Selected Close Price as the target

Applied MinMaxScaler (0 - 1)

Created sequences using a 60-day window

Split data into train/test chronologically

🤖 3. Model Development
---
SimpleRNN Model

SimpleRNN layer (50 units)

Dropout

Dense output

LSTM Model
---

LSTM layer (50 units)

Dropout

Dense output

Compilation

Loss: MSE

Optimizer: Adam

📊 4. Multi-Step Forecasting
---
Models predict the Tesla closing price for:

1-day ahead

5-days ahead

10-days ahead

RMSE is calculated for each horizon.

🧪 5. Evaluation Metrics
---
RMSE (Root Mean Squared Error)

Comparison between SimpleRNN vs LSTM

Observed performance difference across time horizons

🏁 Final Conclusion
---
LSTM consistently outperforms SimpleRNN

Better long-term dependency handling

More stable predictions for 5-day & 10-day forecasting

LSTM is recommended for stock price prediction tasks

📦 Installation
pip install -r requirements.txt


Common packages used:

numpy
pandas
matplotlib
tensorflow
scikit-learn
---
▶️ Run the Notebook

Open Jupyter Notebook:

jupyter notebook


Then run:

notebooks/tesla_stock_prediction.ipynb
