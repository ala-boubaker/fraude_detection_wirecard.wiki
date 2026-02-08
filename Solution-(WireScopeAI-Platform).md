# 🛠️ Solution (WireScopeAI Platform)

WireScopeAI implements a **layered intelligence architecture**.

---

## 🔹 Layer 1 — Market Anomaly Detection (Unsupervised)

Model: Isolation Forest

Inputs:
- Close price
- Daily return
- Trading volume

Outputs:
- anomaly labels
- anomaly scores
- abnormal time windows

Purpose:
Detect unusual behaviour without prior fraud labels.

---

## 🔹 Layer 2 — Predictive Modeling (Supervised)

Model: XGBoost Regressor

Process:
- train on stable market period
- predict during anomaly period
- evaluate deviation

Metrics:
- MAE
- MSE
- RMSE
- R²

Purpose:
Understand how models behave under abnormal regimes.

---

## 🔹 Layer 3 — Sentiment Intelligence (NLP)

Model: BERT multilingual sentiment

Sources:
- news articles
- press releases
- social media

Scores:
-2 (very negative) → +2 (very positive)

Purpose:
Link public sentiment with anomaly spikes.

---

## 🔹 Combined Intelligence

When aligned together:

Anomaly + Prediction Error + Negative Sentiment  
= strong early fraud signal

---

## ✅ Outcome

- earlier detection
- interpretable signals
- forensic-ready insights
- open research reproducibility
