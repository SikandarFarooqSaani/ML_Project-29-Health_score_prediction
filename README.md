# 🏃 Health & Lifestyle Regression Project  

---

## 📌 Project Overview  
This project uses **health and lifestyle data** to predict outcomes (target variable) using regression models.  
The dataset is clean with no missing or duplicated values, and it provides a good playground for comparing different regression techniques.  

---

## 📂 Dataset  
📊 **Dataset Link:** [Health and Lifestyle Data for Regression](https://www.kaggle.com/datasets/pratikyuvrajchougule/health-and-lifestyle-data-for-regression)  

- Shape → **(1000, 8)**  
- No null or duplicated values  
- Data types are consistent  
- Train-test split: **80:20**  

---

## ⚙️ Tech Stack & Libraries  
- **Python** 🐍  
- **NumPy, Pandas** → Data handling  
- **Scikit-learn** → Regression models, RandomizedSearchCV, Voting Regressor  
- **Matplotlib / Seaborn** → Visualization  

---

## 🚀 Models & Experiments  

### 🔹 K-Nearest Neighbors (KNN)  
- R² Score (k=5) → **0.74**  
- After RandomizedSearchCV → **0.72**  

---

### 🔹 Linear Regression  
- Baseline R² → **0.80**  
- With RandomizedSearchCV → **0.83** ✅ (Best performance)  

---

### 🔹 Decision Tree  
- Baseline R² → **0.65**  
- Feature importance: **Diet Quality** had the biggest influence on splits 🌱  
- With RandomizedSearchCV → **0.55** (Overfitting issue)  

---

### 🔹 Ridge & Lasso Regression  
- Both → **0.80 R²**  
- Very stable results, similar to plain Linear Regression  

---

### 🔹 SGD Regressor  
- R² Score → ~**0.80**  
- Similar performance to linear-based models  

---

### 🔹 Voting Regressors  
- **Voting (LR + DT + KNN)** → **0.80 R²**  
- **Voting (LR + DT + KNN + Ridge + Lasso)** → **0.80 R²**  
- No major gain, but stable ensemble performance  

---

## 📊 Results  

| Model                     | R² Score | Notes |
|----------------------------|----------|-------|
| KNN (k=5)                 | 0.74     | Baseline |
| KNN (RSCV)                | 0.72     | Slight drop |
| Linear Regression         | 0.80     | Strong baseline |
| Linear Regression (RSCV)  | **0.83** ✅ | Best overall |
| Decision Tree             | 0.65     | Weak |
| Decision Tree (RSCV)      | 0.55     | Overfit |
| Ridge Regression          | 0.80     | Same as LR |
| Lasso Regression          | 0.80     | Same as LR |
| SGD Regressor             | ~0.80    | Consistent |
| Voting (LR, DT, KNN)      | 0.80     | Stable |
| Voting (LR, DT, KNN, Ridge, Lasso) | 0.80 | Stable |

---

## 💡 Key Takeaways  
- **Linear Regression (with tuning)** is the **best performer** in this dataset 🎯  
- **Decision Trees struggled** and even got worse after tuning → suggests the dataset is better suited for linear relationships than tree-based splits  
- **Diet Quality** was the most important feature in DT, showing strong lifestyle impact  
- Ensemble voting helped stabilize results but did not beat tuned Linear Regression  
- Ridge, Lasso, and SGD showed that regularization doesn’t significantly improve over plain LR here  

---

## 🎯 Conclusion  
This project shows that **simple linear models can sometimes outperform complex models** when the dataset structure aligns with linear patterns.  
Regularization and ensembling helped maintain consistency, but **Linear Regression with RandomizedSearchCV (0.83 R²)** was the clear winner.  

---
