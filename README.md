# "Optimized Machine Learning for Real Estate Valuation
A machine learning project to predict house prices in Seattle

## Advanced Regression for Seattle Real Estate Valuation

## 1. Objective
To develop and optimize a high-performance machine learning model for predicting Seattle housing prices. This project showcases a complete, end-to-end data science workflow, from data preprocessing to rigorous model evaluation and optimization.

## 2. Methodology
A systematic approach was employed to ensure a robust and reliable final model:
-> **Data Preprocessing:** Performed data imputation on the `lot_size` feature using a median-based strategy to ensure robustness against outliers and standardized inconsistent units.
 -> **Exploratory Data Analysis (EDA):** Conducted a thorough visual analysis to identify key relationships, revealing a strong linear correlation between house size and price.
-> **Feature Engineering:** Transformed the `zip_code` variable into a high-dimensional categorical feature using one-hot encoding to capture the non-linear impact of location.
-> **Comparative Model Evaluation:** Empirically tested and compared three distinct regression algorithms—Ridge (Linear), Random Forest (Bagging Ensemble), and Gradient Boosting (Boosting Ensemble)—to scientifically select the most effective model architecture.
-> **Hyperparameter Tuning:** Conducted a comprehensive search for optimal model settings using 5-fold cross-validation with GridSearchCV, significantly improving the performance of the champion model (Random Forest).

## 3. Key Results
The final, optimized Random Forest model demonstrated a tangible improvement over the baseline, achieving:
-> **Final Mean Absolute Error (MAE):** $201,032
-> **Final R-squared (R²):** 0.61

Feature importance analysis confirmed that `size` and specific `zip_code` features were the most influential price predictors.

## 4. Technologies Used
-> Python
-> Scikit-learn, Pandas, NumPy
-> Matplotlib, Seaborn
-> Jupyter Notebook

## 5. How to Run
1.  Clone the repository.
2.  Install dependencies (preferably in a virtual environment).
3.  Open and execute the `house price prediction.ipynb` notebook.
