# 🏗️ Architecture

## 🔄 Data Flow

1. Load stock data (OHLCV)
2. Clean + sort
3. Feature engineering
4. Isolation Forest
5. XGBoost training
6. Sentiment scoring
7. Alignment + visualization
8. Metrics + reporting

---

## 🔧 Components

### 📦 Market Data Module
Handles time-series ingestion and preprocessing.

### 🔍 Anomaly Engine
Isolation Forest detection.

### 📈 Prediction Engine
XGBoost forecasting.

### 📰 Sentiment Engine
BERT sentiment scoring.

### 📊 Visualization Layer
Plots + evaluation metrics.

---

## 🎯 Design Principles

- modular
- explainable
- reproducible
- open-source
- research-friendly
