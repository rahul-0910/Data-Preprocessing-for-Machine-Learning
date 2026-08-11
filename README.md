# Data Preprocessing for Machine Learning

**Codveda Technology — Machine Learning Internship | Level 1, Task 1**

## 📋 Description

This project preprocesses the Titanic dataset to make it ready for machine learning. It covers the core preprocessing steps every ML pipeline needs: handling missing data, encoding categorical variables, scaling numerical features, and splitting the data into training and testing sets.

## 🎯 Objectives

- [x] Handle missing data (fill with median/mode, drop sparse columns)
- [x] Encode categorical variables (label encoding + one-hot encoding)
- [x] Normalize/standardize numerical features
- [x] Split the dataset into training and testing sets

## 🛠️ Tools & Libraries

- Python 3
- pandas
- scikit-learn
- seaborn (used only to load the sample Titanic dataset)

## 📂 Project Structure

```
Data Preprocessing/
├── task1_data_preprocessing.py   # Main preprocessing script
├── X_train.csv                   # Generated: training features
├── X_test.csv                    # Generated: testing features
├── y_train.csv                   # Generated: training labels
├── y_test.csv                    # Generated: testing labels
└── README.md
```

## 🚀 How to Run

1. Install the required packages:
   ```bash
   pip install pandas scikit-learn seaborn
   ```
   *(On Kali/Debian systems, add `--break-system-packages` if pip blocks a system-wide install, or use a virtual environment.)*

2. Run the script:
   ```bash
   python task1_data_preprocessing.py
   ```

3. Output files (`X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv`) will be saved in the same folder, ready for use in later tasks (e.g., Linear Regression, KNN).

## 🔍 What the Script Does

| Step | Details |
|---|---|
| **Load data** | Loads the Titanic dataset via seaborn |
| **Missing values** | `age` → filled with median · `embarked` → filled with mode · `deck` → dropped (77% missing) · `embark_town` → dropped (redundant with `embarked`) |
| **Encoding** | `sex` → label encoded (male=1, female=0) · `embarked` → one-hot encoded |
| **Train/test split** | 80% train / 20% test, stratified on the target, split *before* scaling to prevent data leakage |
| **Scaling** | `StandardScaler` applied to numeric columns (`age`, `fare`, `sibsp`, `parch`, `pclass`), fit only on training data |

## 📊 Dataset

The [Titanic dataset](https://www.kaggle.com/c/titanic) — a classic, beginner-friendly dataset containing both missing values and categorical fields, making it ideal for demonstrating preprocessing techniques.

## ✅ Result

- Final training set: 712 rows × 8 features
- Final testing set: 179 rows × 8 features
- 0 missing values remaining after cleaning

## 📎 Part of the Codveda ML Internship

This task is part of the Codveda Technology Machine Learning internship task list (Level 1 – Basic). Learn more at [www.codveda.com](https://www.codveda.com).
