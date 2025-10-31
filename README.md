# 💉 Diabetes Progression Prediction using Decision Tree Regressor

This project demonstrates a machine learning approach to predict the **quantitative measure of diabetes disease progression** one year after baseline, using the well-known **`sklearn.datasets.load_diabetes`** dataset.

A **Decision Tree Regressor** is initially trained, followed by **Hyperparameter Tuning** using Grid Search Cross-Validation to optimize the model's performance.

## 📁 Project Structure

The project is contained within a single Jupyter Notebook:

* **`Diabetes Prediction.ipynb`**: Contains all code for data loading, preprocessing, model training, hyperparameter tuning, and evaluation.

## 📊 Dataset Overview

The dataset is sourced from **`sklearn.datasets.load_diabetes`**.

| Characteristic | Value |
| :--- | :--- |
| **Number of Instances** | 442 |
| **Number of Features** | 10 (Numeric Predictive Values) |
| **Target Variable** | A continuous, quantitative measure of disease progression one year after baseline (Regression). |
| **Feature Scaling** | All features are **mean centered and scaled**. |

### Feature Descriptions
| Feature | Description |
| :--- | :--- |
| `age` | Age in years |
| `sex` | Sex |
| `bmi` | Body Mass Index |
| `bp` | Average Blood Pressure |
| `s1` | tc, total serum cholesterol |
| `s2` | ldl, low-density lipoproteins |
| `s3` | hdl, high-density lipoproteins |
| `s4` | tch, total cholesterol / HDL |
| `s5` | ltg, possibly log of serum triglycerides level |
| `s6` | glu, blood sugar level |

## 🚀 Results & Performance

The project successfully improved the model performance from a poor baseline to a significantly better, tuned model.

### Initial Baseline Model (Default Decision Tree)

| Metric | Score | Note |
| :--- | :--- | :--- |
| **R² Score** | **-0.156** | Indicates the default model performs worse than a simple mean prediction. |
| **Mean Absolute Error (MAE)** | 64.58 | |
| **Mean Squared Error (MSE)** | 7229.08 | |

### Hyperparameter Tuning

**`GridSearchCV`** was performed using the following parameter space:
```python
params = {
    'criterion': ['squared_error', 'friedman_mse', 'absolute_error', 'poisson'],
    'max_depth': [1, 2, 3, 4, 5],
    'splitter': ['best', 'random'],
    'max_features': ['auto', 'sqrt', 'log2']
}
Optimal Parameters Found:

{'criterion': 'squared_error',
 'max_depth': 3,
 'max_features': 'sqrt',
 'splitter': 'best'}

Final Optimized Model Performance
The model trained with the best parameters shows a significant performance gain
Metric,Score,Improvement
R² Score,0.410,41% of variance explained.
Mean Absolute Error (MAE),48.57,Reduced by ~25%
Mean Squared Error (MSE),3686.83,Reduced by ~50%

This is the complete README.md file for your Diabetes Prediction project, ready for you to copy and paste.Markdown# 💉 Diabetes Progression Prediction using Decision Tree Regressor

This project demonstrates a machine learning approach to predict the **quantitative measure of diabetes disease progression** one year after baseline, using the well-known **`sklearn.datasets.load_diabetes`** dataset.

A **Decision Tree Regressor** is initially trained, followed by **Hyperparameter Tuning** using Grid Search Cross-Validation to optimize the model's performance.

## 📁 Project Structure

The project is contained within a single Jupyter Notebook:

* **`Diabetes Prediction.ipynb`**: Contains all code for data loading, preprocessing, model training, hyperparameter tuning, and evaluation.

## 📊 Dataset Overview

The dataset is sourced from **`sklearn.datasets.load_diabetes`**.

| Characteristic | Value |
| :--- | :--- |
| **Number of Instances** | 442 |
| **Number of Features** | 10 (Numeric Predictive Values) |
| **Target Variable** | A continuous, quantitative measure of disease progression one year after baseline (Regression). |
| **Feature Scaling** | All features are **mean centered and scaled**. |

### Feature Descriptions
| Feature | Description |
| :--- | :--- |
| `age` | Age in years |
| `sex` | Sex |
| `bmi` | Body Mass Index |
| `bp` | Average Blood Pressure |
| `s1` | tc, total serum cholesterol |
| `s2` | ldl, low-density lipoproteins |
| `s3` | hdl, high-density lipoproteins |
| `s4` | tch, total cholesterol / HDL |
| `s5` | ltg, possibly log of serum triglycerides level |
| `s6` | glu, blood sugar level |

## 🚀 Results & Performance

The project successfully improved the model performance from a poor baseline to a significantly better, tuned model.

### Initial Baseline Model (Default Decision Tree)

| Metric | Score | Note |
| :--- | :--- | :--- |
| **R² Score** | **-0.156** | Indicates the default model performs worse than a simple mean prediction. |
| **Mean Absolute Error (MAE)** | 64.58 | |
| **Mean Squared Error (MSE)** | 7229.08 | |

### Hyperparameter Tuning

**`GridSearchCV`** was performed using the following parameter space:
```python
params = {
    'criterion': ['squared_error', 'friedman_mse', 'absolute_error', 'poisson'],
    'max_depth': [1, 2, 3, 4, 5],
    'splitter': ['best', 'random'],
    'max_features': ['auto', 'sqrt', 'log2']
}
Optimal Parameters Found:{'criterion': 'squared_error',
 'max_depth': 3,
 'max_features': 'sqrt',
 'splitter': 'best'}

Final Optimized Model Performance
The model trained with the best parameters shows a significant performance gain.MetricScoreImprovementR² Score0.41041% of variance explained.Mean Absolute Error (MAE)48.57Reduced by ~25%Mean Squared Error (MSE)3686.83Reduced by ~50%📈 Key Visualizations (from Notebook)
Decision Tree Visualization: Shows the structure and decision nodes of the initially trained model.
Feature Correlation Heatmap: Illustrates the linear relationships between the 10 input features.

Dependencies
This notebook requires the following Python libraries:
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn (sklearn)
