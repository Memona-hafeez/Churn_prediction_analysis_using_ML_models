# 📉 Churn Prediction Analysis Using ML Models

This repository contains the implementation of a **Customer Churn Prediction System** using various Machine Learning models.

Customer churn refers to the phenomenon where customers stop using a company’s product or service. Predicting churn using historical data can help businesses take proactive action to retain customers and reduce revenue loss.

This project explores the churn dataset, performs data preprocessing, trains multiple machine learning models, evaluates performance, and visualizes results.

---

## 🧠 Project Overview

Customer churn prediction is a classic classification problem where the goal is to predict whether a customer will leave (churn) or stay with the company based on available features such as demographics, service usage, account details, and billing information.

This project focuses on:

✔ Loading and exploring churn dataset  
✔ Handling missing values and feature encoding  
✔ Training multiple models  
✔ Model comparison and evaluation  
✔ Saving the best model for future use

---

## 📁 Project Structure

```
Churn_prediction_analysis_using_ML_models/
├── data/                       # Dataset files (CSV, Excel, etc.)
├── notebooks/                  # Jupyter notebooks for EDA & modeling
├── src/
│   ├── data_preprocessing.py   # Data cleaning & feature engineering
│   ├── train_models.py         # ML model training
│   ├── evaluate_models.py      # Evaluation metrics & plots
│   └── predict.py              # Churn prediction script
├── models/                     # Saved ML models
├── requirements.txt            # Python dependencies
├── README.md                  # Project documentation
└── LICENSE
```

---

## 🛠 Tools & Technologies

- **Python 3.x**
- **Pandas & NumPy** for data handling
- **Scikit-learn** for ML models
- **Matplotlib & Seaborn** for visualization
- **Jupyter Notebook** for interactive analysis

---

## ⚙️ Dependencies

Install required libraries:

```bash
pip install -r requirements.txt
```

Example dependencies:

```
pandas
numpy
scikit-learn
matplotlib
seaborn
joblib
```

---

## 🧪 Dataset

The churn dataset typically includes customer attributes such as:

| Feature             | Description                     |
|---------------------|---------------------------------|
| customerID          | Unique customer identifier      |
| gender              | Male/Female                     |
| SeniorCitizen       | 1 or 0                          |
| tenure              | Months with company             |
| Contract            | Type of contract                |
| MonthlyCharges      | Monthly billing amount          |
| TotalCharges        | Total billing amount            |
| Churn               | Yes/No (Target variable)        |

Place the dataset file (e.g., `churn_data.csv`) in the `data/` folder.

---

## 🔍 Exploratory Data Analysis

Perform EDA to understand:

- Distribution of churn vs non-churn
- Feature correlations
- Missing value analysis
- Numerical variable distributions

Example:

```python
import pandas as pd
df = pd.read_csv("data/churn_data.csv")
df.head()
```

---

## 🧹 Data Preprocessing

Preprocessing steps often include:

✔ Handling missing values  
✔ Encoding categorical variables  
✔ Scaling numerical features  
✔ Splitting data train/test sets

Run preprocessing:

```bash
python src/data_preprocessing.py
```

---

## 🚀 Model Training

Train multiple ML models and compare results:

```bash
python src/train_models.py
```

Common models used:

- Logistic Regression  
- Decision Tree  
- Random Forest  
- Support Vector Machine  
- XGBoost (optional)

Training script outputs accuracy and saved models in `models/`.

---

## 📊 Model Evaluation

Evaluate trained models on test data:

```bash
python src/evaluate_models.py
```

Metrics reported:

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Confusion Matrix

Visualize performance using bar charts and confusion matrices.

---

## 🧠 Prediction

Predict churn for new customer data:

```bash
python src/predict.py \
    --model models/best_model.pkl \
    --input new_customer.csv
```

Output provides churn prediction for each record.

---

## 📈 Example Results

Example prediction summary:

```
Model: Random Forest
Accuracy: 82.5%
F1 Score: 0.79

Prediction: Churn = Yes (0.87 confidence)
```

---

## 💡 Tips for Improvement

✨ Use SMOTE to balance classes  
✨ Tune hyperparameters with GridSearch  
✨ Try ensemble models like XGBoost  
✨ Create dashboards for results

---

## 📜 License

This project is licensed under the MIT License.

---

⭐ If this repository was helpful, please give it a star!
