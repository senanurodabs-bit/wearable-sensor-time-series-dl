# Multivariate Time Series Deep Learning — Wearable Sensor Data

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)]()
[![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)]()
[![Deep Learning](https://img.shields.io/badge/Models-ANN%20%7C%20SimpleRNN%20%7C%20LSTM-purple?style=flat-square)]()
[![Metric](https://img.shields.io/badge/Best%20R%C2%B2-0.935-success?style=flat-square)]()

## 📌 Overview
This project applies **deep learning architectures** to model and forecast multivariate time series data collected from **wearable technology and smart sensors** (heart-rate and activity metrics). It compares feedforward and recurrent neural network structures to capture temporal dependencies effectively.

## 🔬 Methodology & Models
- **Data Preprocessing:** Time-series windowing, normalization/scaling, and train-test split preserving temporal order.
- **Architectures Compared:**
  - **ANN (Artificial Neural Network):** Baseline feedforward model.
  - **SimpleRNN:** Basic recurrent architecture capturing short-term sequences.
  - **LSTM (Long Short-Term Memory):** Gated recurrent network designed to learn longer-term temporal patterns.
- **Best Performance:** Achieved **$R^2 = 0.935$** in modeling heart-rate and activity patterns.

## 📂 Repository Structure
```text
wearable-sensor-time-series-dl/
├── README.md
├── notebooks/       # Cleaned Jupyter Notebooks (.ipynb) or HTML reports
├── visuals/         # Loss curves, actual vs. predicted plots, metric comparisons
└── requirements.txt # Python dependencies
```

## 🛠️ Tech Stack & Libraries
- **Language:** Python
- **Deep Learning:** `keras` / `tensorflow`
- **Data Processing:** `pandas`, `numpy`, `scikit-learn`
- **Visualization:** `matplotlib`, `seaborn`

---
*Author: **Senanur Odabaş** — For inquiries or collaboration, reach out via [Email](mailto:senanurodabs@gmail.com) or connect on LinkedIn.*
