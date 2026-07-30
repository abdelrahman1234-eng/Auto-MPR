# Auto-MPR
# 🚗 Auto MPG Prediction — Regression Analysis

A machine learning project that predicts a car's fuel efficiency (**miles per gallon**) based on its technical specifications, using the classic **Auto MPG dataset**.

## 📌 Project Overview

This project walks through a complete regression workflow: cleaning raw data, exploring relationships between features, encoding categorical variables, and training regression models to predict fuel efficiency.

## 📊 Dataset

The dataset contains technical specs for 398 cars from the 1970s–1980s, including:

| Column | Description |
|---|---|
| `mpg` | Miles per gallon (target variable) |
| `cylinders` | Number of engine cylinders |
| `displacement` | Engine size (cubic inches) |
| `horsepower` | Engine horsepower |
| `weight` | Vehicle weight (lbs) |
| `acceleration` | Time to accelerate (seconds) |
| `model year` | Year of the car model |
| `origin` | Country of origin (1 = USA, 2 = Europe, 3 = Japan) |
| `car name` | Make and model of the car |

## 🔧 Data Cleaning & Preprocessing

- Identified and handled missing values disguised as `"?"` in the `horsepower` column, converting the column to a proper numeric (`float`) type.
- Checked for null values across all columns using `df.isnull().sum()`.
- Encoded the categorical `origin` column using **One-Hot Encoding** (`pd.get_dummies`) to avoid introducing false ordinal relationships between countries.

## 📈 Exploratory Data Analysis (EDA)

- Visualized the distribution of cars by `origin` using histograms.
- Generated scatter plots of each numerical feature against `mpg` to visually inspect linear and non-linear relationships (e.g., `weight` vs `mpg`, `horsepower` vs `mpg`).
- Used descriptive statistics (`df.describe()`) to understand the spread and scale of each feature.

## 🤖 Modeling

- Split the dataset into **training (80%)** and **testing (20%)** sets using `train_test_split`.
- Trained a **Linear Regression** model to predict `mpg` from the available features.
- Evaluated model performance using the **R² score**.
- Explored **Polynomial Regression** to capture non-linear relationships between features (e.g., `horsepower`, `weight`) and `mpg`.

## 🛠️ Tech Stack

- Python
- Pandas / NumPy — data manipulation
- Matplotlib — data visualization
- Scikit-learn — modeling & evaluation

## 📂 Project Structure

```
├── AutoMPGProject.ipynb   # Main notebook with full analysis
├── auto-mpg.csv           # Dataset
└── README.md
```

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib scikit-learn
jupyter notebook AutoMPGProject.ipynb
```

## 📌 Key Takeaways

- Heavier cars with larger engines tend to have lower fuel efficiency, confirming a clear negative correlation between `weight`/`horsepower` and `mpg`.
- Some feature-target relationships appear non-linear, suggesting polynomial regression may outperform a simple linear model for certain features.

---
*Dataset source: UCI Machine Learning Repository — Auto MPG Data Set*
