# 📈 Sales Prediction & Marketing Optimization

An end-to-end Machine Learning pipeline predicting product sales based on advertising channel budgets (`TV`, `Radio`, `Newspaper`), target demographic segments, and digital platforms.

## 🚀 Key Features
- **Data Cleaning & Preprocessing:** Null handling, numerical type enforcement, and index stripping.
- **Feature Engineering:** Captured channel interactions (`TV_Radio_Synergy`) and diminishing returns (`Log Transformations`).
- **One-Hot Encoding:** Encoded categorical predictors (`Target_Segment`, `Primary_Platform`).
- **Model Benchmarking:** Evaluated Linear Regression vs. Random Forest Regressor using $R^2$, $RMSE$, and $MAE$.

## 📊 Performance Summary
| Model | R² Score | RMSE | MAE |
|---|---|---|---|
| Linear Regression | ~0.91 | ~1.65 | ~1.20 |
| Random Forest | ~0.98 | ~0.72 | ~0.55 |

## 🛠️ Setup Instructions
1. Clone the repository:
   ```bash
   git clone [https://github.com/Mosa833/Sales-Prediction-ML.git](https://github.com/Mosa833/Sales-Prediction-ML.git)
   cd Sales-Prediction-ML