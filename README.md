# Car-Price-Predection
<!-- Banner -->
<p align="center">
  <img src="images/banner.png" alt="Car Price Prediction Banner" width="100%">
</p>

<h1 align="center"> Car Price Prediction using Machine Learning</h1>

<p align="center">
Predicting used car prices using Machine Learning with data preprocessing, exploratory data analysis (EDA), feature engineering, and regression models.
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![License](https://img.shields.io/badge/License-MIT-red)

</p>

---

#  Overview

This project develops a complete Machine Learning pipeline to predict used car prices.

The workflow includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Outlier Detection
- Feature Engineering
- Data Preprocessing
- Regression Modeling
- Model Evaluation

---

#  Project Structure

```text
Car-Price-Prediction/
│
├── data/
│   └── car_price.csv
│
├── images/
│   ├── correlation_heatmap.png
│   ├── pairplot.png
│   ├── ...
│
├── notebooks/
│   └── car-price-prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

#  Dataset

The dataset contains information about used cars including:

- Brand
- Model
- Year
- Mileage
- Engine Size
- Fuel Type
- Transmission
- Owner
- Price (Target)

---

# 🔍 Exploratory Data Analysis

## Price Distribution

<p align="center">
<img src="images/Histplot & Box plot for Price.png" width="700">
</p>

---

## Correlation Heatmap

<p align="center">
<img src="images/Heat Map.png" width="700">
</p>

---

## Pair Plot

<p align="center">
<img src="images/Pair Plot .png" width="700">
</p>

---

#  Data Preprocessing

The preprocessing pipeline includes:

- Removing duplicate records
- Handling missing values
- Outlier Detection
- One-Hot Encoding
- Feature Scaling
- Feature Engineering

---

#  Machine Learning Model

The project uses:

- Linear Regression

Evaluation Metrics:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

#  Results

| Metric | Value |
|---------|------:|
| R² Score |83.11 % |
| RMSE | 2093.793443606538|

---

#  Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

# Installation

```bash
git clone https://github.com/abdoantaaaar/Car-Price-Prediction.git

cd Car-Price-Prediction

pip install -r requirements.txt
```

---

#  Run

```bash
jupyter notebook
```

Open:

```
notebooks/car-price-prediction.ipynb
```

---

# 📌 Future Improvements

- Random Forest Regressor
- XGBoost Regressor
- CatBoost Regressor
- Hyperparameter Tuning
- Cross Validation
- Model Deployment using Streamlit

---

#  Author

**Abdelrahman Antar**

- AI & Machine Learning Student
- Faculty of Computers and Artificial Intelligence



---
