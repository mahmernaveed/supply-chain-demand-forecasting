# 📊 Supply Chain Demand Forecasting with External Factors

## 📌 Overview
This project focuses on improving demand forecasting accuracy in supply chain systems by incorporating external factors such as holidays, promotions, oil prices, and government programs.

Two large-scale retail datasets were used:
- Walmart M5 Dataset (USA)
- Corporación Favorita Dataset (Ecuador)

The project follows the **CRISP-DM methodology** and applies both machine learning and deep learning models.

---

## 🎯 Objectives
- Improve demand forecasting using external factors
- Compare performance of ML vs DL models
- Identify hidden demand patterns using clustering
- Provide actionable insights for supply chain optimization

---

## 📂 Datasets
- M5 Forecasting Dataset (Walmart)
- Favorita Grocery Sales Dataset

Both datasets contain millions of records with temporal and external features.

---

## 🧠 Models Used

### 🔹 Supervised Learning
- XGBoost (Walmart dataset)
- LSTM (Favorita dataset)

### 🔹 Unsupervised Learning
- K-Means Clustering (both datasets)

---

## ⚙️ Features Engineering
- Time-based features (day, month, weekday)
- Lag features (lag 1, 7, 14, 28)
- Rolling statistics (mean, std)
- External factors:
  - Promotions
  - Holidays
  - Oil prices
  - SNAP (government support)

---

## 📈 Results

| Model     | Dataset   | R² Score | Key Insight |
|----------|----------|---------|------------|
| XGBoost  | Walmart  | 0.71    | Strong baseline for tabular data |
| LSTM     | Favorita | 0.98    | Excellent temporal learning |

### Key Findings:
- External factors improve forecasting accuracy
- Lag features are the most important predictors
- Demand follows a Pareto distribution (80/20 rule)

---

## 🔍 Clustering Insights
- Optimal clusters: **K = 2**
- High-demand vs Low-demand product segmentation
- Helps in inventory and supply chain strategy

---

## 🧪 Evaluation Metrics
- RMSE
- MAE
- MSE
- R² Score
- sMAPE
- wMAPE

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib / Seaborn

---

## 📊 Methodology
CRISP-DM:
1. Business Understanding  
2. Data Understanding  
3. Data Preparation  
4. Modeling  
5. Evaluation  
6. Deployment  

---

## 🚀 How to Run

```bash
# Clone repo
git clone https://github.com/your-username/your-repo-name.git

# Navigate
cd your-repo-name

# Install dependencies
pip install -r requirements.txt

# Run notebooks or scripts
