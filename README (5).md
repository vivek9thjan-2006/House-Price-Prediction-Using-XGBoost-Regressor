# House Price Prediction Using XGBoost Regressor

### 👥 Team: Neural Nexus
1. **Ranit Ghosh**
2. **Rittik Das**
3. **Soumyadeep Das**
4. **Vivek Majumder**

---

## 📌 Project Overview
This project estimates the sale price (`price`) of residential properties in King County (Seattle, USA) from size, build quality, age, location and neighbourhood measures. **XGBoost Regressor** captures the non-linear interactions between them to give automated valuations.

---

## 📂 Project Structure

```
House-Price-Prediction-XGBoost/
│
├── House_Price_Prediction_XGBoost.ipynb   <- EDA, modelling, explainability, prediction
├── kc_house_data.csv                      <- 21,613 sales x 21 columns (May 2014 to May 2015)
├── .gitignore
├── requirements.txt
└── README.md
```

Running the notebook creates `house_price_model.pkl`, which is not committed.

---

## ⚙️ Environment Setup & Execution

```powershell
# 1. Create the virtual environment
python -m venv .venv

# 2. Activate it (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# 3. Upgrade packaging tools
python -m pip install --upgrade pip setuptools wheel

# 4. Install project dependencies
python -m pip install -r requirements.txt

# 5. Open the notebook, then run all cells
jupyter notebook House_Price_Prediction_XGBoost.ipynb
```

On macOS or Linux, activate with `source .venv/bin/activate`.

---

## 🔬 Method
- Corrected an implausible 33-bedroom entry to 3.
- Engineered age, renovation, neighbourhood comparison and distance-to-city features.
- 80/20 split grouped by house ID, so repeat sales do not appear in both sets.
- Zipcode target encoding inside the pipeline, and a log-transformed target.
- Baselines compared with 3-fold grouped cross-validation, followed by randomised search on MAPE.

---

## 📊 Key Results

### Baselines (cross-validation on training data)
| Model | MAE ($) | RMSE ($) | MAPE | R² |
|-------|---------|----------|------|----|
| **XGBoost (default)** | **67,089** | **129,012** | **12.31%** | **0.875** |
| Random Forest | 69,387 | 138,537 | 12.55% | 0.856 |
| Ridge Regression | 78,983 | 141,279 | 14.40% | 0.850 |
| Median guess | 220,953 | 376,000 | 42.50% | -0.059 |

### Tuned XGBoost (held-out test set)
| MAE ($) | RMSE ($) | MAPE | R² |
|---------|----------|------|----|
| 59,036 | 104,751 | 11.04% | 0.921 |

- Training R² is 0.974 against 0.921 on test, which shows some overfitting.
- On later sales (from March 2015, trained on earlier ones): R² 0.889, MAPE 12.15%.
- The estimated price range contained the actual price for 79.8% of test houses.

---

## 🔍 Key Insights
- Zipcode, living area, latitude, grade and distance to Seattle are the most influential features.
- Errors are largest for houses above $2 million, which the model tends to underprice.

## ⚠️ Limitations
- One county and one year of sales, so prices are not valid for today or other places.
- No data on interiors, schools or crime.

## 🚀 Future Work
School and transport data, LightGBM or CatBoost, a longer search and a Streamlit app.
