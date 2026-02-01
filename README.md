# 🚕 Taxi Demand Forecasting (Time Series ML Project)

## 📌 What is this project about?
This project builds a machine learning model to predict **hourly taxi demand** at airports using historical ride order data.

Accurate demand forecasting helps:
- Attract more drivers during peak hours
- Reduce passenger wait times
- Improve operational planning

The focus is on **time-aware modeling, reliable validation, and preventing data leakage**, not just achieving a low error score.

---

## 🧩 The Problem
Taxi demand changes throughout the day and week, showing strong **temporal patterns**.
To make accurate predictions, the model must learn:

- Short-term demand trends
- Daily seasonality (rush hours vs late nights)
- Weekly patterns (weekdays vs weekends)

This project treats the task as a **time series forecasting problem**, where only past data is used to predict the future.

---

## 🛠️ Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📂 About the Data
The dataset contains historical taxi order counts recorded over time.

- Each row represents a timestamp
- The target variable is the **number of taxi orders per hour**

The data is resampled to hourly intervals to create a consistent time series.

---

## ⚙️ How the Work is Done

### 1) Time Series Exploration
- Visualized demand over time
- Identified daily and weekly seasonality
- Observed trends and fluctuations

### 2) Feature Engineering
To help the model understand temporal patterns, we created:
- **Lag features** (previous hours’ demand)
- **Rolling averages** (recent trends)
- **Time-based features** (hour of day, day of week)

All features were built using **only past data** to avoid data leakage.

### 3) Train-Test Split
The data was split **chronologically**:
- First 90% → training set
- Last 10% → test set

This simulates real-world forecasting where future data is unknown.

### 4) Model Training
We evaluated multiple models:
- Baseline (previous hour’s demand)
- Linear Regression
- Random Forest Regressor

### 5) Model Evaluation
Performance was measured using **Root Mean Squared Error (RMSE)**.

Project requirement:
**RMSE ≤ 48 on the test set**

---

## 📈 Results
| Model | RMSE |
|------|------|
| Baseline (Lag-1) | ≈ 58.9 |
| Linear Regression | ≈ 45.1 |
| Random Forest | **≈ 43** |

The Random Forest model performed best and met the project requirement.

---

## 🎯 Key Conclusions
- Taxi demand shows strong **temporal dependence and seasonality**
- Feature engineering is crucial in time series forecasting
- Preventing data leakage is essential for realistic evaluation
- Nonlinear models like Random Forest can better capture complex demand patterns

---

## 🧠 Why This Project Matters
This project demonstrates practical skills in:
- Time series preprocessing
- Feature engineering for forecasting
- Proper validation strategies
- Model comparison and interpretation

These techniques are widely used in real-world demand forecasting, logistics, and operations planning.
