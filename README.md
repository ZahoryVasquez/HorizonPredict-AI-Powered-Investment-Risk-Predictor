# 🌌 HorizonPredict — AI-Powered Investment Risk Predictor

*AI-Powered Investment Risk Assessment*

![Python](https://img.shields.io/badge/Python-3.10-blue)
![LightGBM](https://img.shields.io/badge/LightGBM-Tuned-green)
![Optuna](https://img.shields.io/badge/Optuna-Optimization-orange)
![Status](https://img.shields.io/badge/Status-Research-lightgrey)

---

## 📌 Project Overview

**Business Problem:**
Traditional investment analysis often relies on basic financial ratios and fails to detect subtle red flags that experienced auditors recognize. This creates information asymmetry and increases investment risk.

**Proposed Solution:**
Develop an AI-powered **investment assistant** that predicts stock return probabilities across **short-term (5-day), medium-term (90-day), and long-term (252-day)** horizons.
👉 *Think of it as your personal HorizonPredict investment assistant!*

---

## 🎯 Goals

* Predict **positive return probabilities** across **short (5d), medium (90d), and long-term (252d)** horizons.
* Build a **binary classification system** where:

  * `1` → Expected **positive return** (above the median for that horizon).
  * `0` → Expected **non-positive return** (below or equal to the median).
* Evaluate different models (**Logistic Regression, Random Forest, LightGBM**) and identify the **best-performing predictive model**.

  * Logistic Regression → discarded early (low accuracy).
  * Random Forest → initially promising but suffered from **overfitting**, even after tuning.
  * LightGBM → after scaling + hyperparameter tuning with **Optuna**, it became the **best-performing model across all horizons**.
* **Bot Integration:** Build a bot that allows users to select a stock and horizon (short/medium/long) and receive predicted probabilities and binary risk signals.
* Enrich data and apply audit-style feature engineering to enhance prediction quality.

---

## 📊 Dataset

* Base dataset: [S\&P 500 Stocks Dataset (Kaggle)](https://www.kaggle.com/datasets/camnugent/sandp500/data).
* Enrichment: added **Yahoo Finance** data (fundamental ratios, technical indicators, momentum measures) for better predictive power.

---

## 🛠 Data Enrichment & Cleaning

Steps performed:

* **Feature Engineering:**

  * Technical: `price_momentum`, `volume_ma`, `volume_ratio`.
  * Composite scores: `composite_score`.
  * Financial ratios (from Yahoo Finance): `PE_Ratio`, `PB_Ratio`, `ROE`, `ROA`, `Debt_to_Equity`, `Current_Ratio`.

* **Outlier Cleaning:**

  * Capped at 1st and 99th percentiles to reduce extreme distortions.
  * Visual inspection with **histograms + boxplots** before/after cleaning.

* **Target Definition:**

  * `target_5d` → short-term (1 if return > median, else 0).
  * `target_90d` → medium-term (1 if return > median, else 0).
  * `target_252d` → long-term (1 if return > median, else 0).

* **Encoding & Dates:**

  * One-hot encoding for **Sector** & **Industry**.
  * Time features extracted: `year`, `month`, `quarter`, `day_of_week`, `is_month_end`, `is_quarter_end`.
  * Dropped redundant columns (`date`, `open`, `low`, `high`, etc.).

---

## 🔍 Modeling Approach

We tested multiple algorithms:

1. **Logistic Regression** → discarded due to low predictive power.
2. **Random Forest** → improved with tuning but showed **overfitting**.
3. **LightGBM (Tuned with Optuna)** → best performer, robust across **short, medium, and long-term horizons**.

---

## 📊 Results

**LightGBM\Tuned** consistently outperformed Random Forest and Logistic Regression.

* Balanced trade-off between **accuracy, precision, recall, F1, and ROC AUC**.
* Lower overfitting vs Random Forest.
* Reliable across all horizons.

```
Horizon      Accuracy   Precision   Recall   F1      ROC AUC
---------------------------------------------------------
5-day        63.19%     62.93%      64.18%  63.55%  68.36%
90-day       83.85%     82.93%      85.24%  84.07%  92.34%
252-day      90.29%     89.62%      91.13%  90.37%  97.04%
```

---

## 💡 Unique Value Proposition

✨ **What makes HorizonPredict different?**

* **Bridges finance & AI**: combines *audit-grade risk assessment* with machine learning.
* **Investment relevance**: predicts the **probability of positive returns** instead of just raw price forecasting.
* **Investor empowerment**: useful for both **retail** and **professional investors** to reduce risk and detect opportunities in the **S\&P 500**.

---

## 🤖 The Investment Bot

Highlights:

* **Inputs:** stock name + horizon (short 5d, medium 90d, long 252d).
* **Outputs:**

  * Probability of positive return.
  * Binary classification (0 = non-positive, 1 = positive).
  * High/Low risk label.
* **Dynamic assessment** based on preprocessed historical + enriched financial data.

---

## 🔮 Future Work

* Add **macroeconomic indicators** to capture market context.
* Explore **deep learning models** (LSTMs, Transformers).
* Improve interpretability with **SHAP values**.
* Build an **interactive dashboard/web app** for real-time predictions.

---

## ⚠️ Disclaimer

This project is strictly **educational and research-focused**.
It is **not** financial advice, investment guidance, or a trading recommendation.

---

## 👩🏽‍💻 Author

**Zahory Vasquez Romero**

* Financial Auditor | Data Science Enthusiast | AI for Finance Explorer
* 🌍 Dreaming of blending **audit expertise + machine learning** to empower better investment decisions.

---
