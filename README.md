# 🏦 Customer Churn Prediction using ANN

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-ANN-red?logo=keras)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-blue?logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-green)

A deep learning project that predicts whether a bank customer will **churn (leave)** using an **Artificial Neural Network (ANN)** built with TensorFlow/Keras. Achieved **~86% accuracy** and **~0.87 ROC-AUC** on a dataset of 10,000 bank customers.

---

## 📌 Problem Statement

Customer churn is one of the biggest challenges in the banking sector. Retaining an existing customer is far cheaper than acquiring a new one. This project builds a predictive model that identifies customers at risk of leaving the bank, enabling the business to take proactive retention actions.

---

## 📁 Project Structure

```
customer-churn-prediction/
│
├── Customer_Churn_Prediction_ANN.ipynb   # Main Jupyter Notebook
├── Churn_Modelling.csv                   # Dataset
├── README.md                             # Project documentation
└── requirements.txt                      # Python dependencies
```

---

## 📊 Dataset

- **Source:** [Kaggle - Churn Modelling Dataset](https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling)
- **Rows:** 10,000 bank customers
- **Columns:** 14 features

| Feature | Description |
|---------|-------------|
| CreditScore | Customer's credit score |
| Geography | Country (France, Spain, Germany) |
| Gender | Male / Female |
| Age | Customer's age |
| Tenure | Years with the bank |
| Balance | Account balance |
| NumOfProducts | Number of bank products used |
| HasCrCard | Has a credit card? (1/0) |
| IsActiveMember | Is an active member? (1/0) |
| EstimatedSalary | Estimated annual salary |
| **Exited** | **Target: Did the customer leave? (1 = Yes, 0 = No)** |

---

## 🔑 Key Findings

- 🇩🇪 **Germany** has the highest churn rate (~32%) compared to France and Spain
- 👩 **Female customers** churn at a higher rate than males (~25% vs ~16%)
- 🎂 **Middle-aged customers (40-60)** are more likely to churn
- 📉 Customers with **fewer products** and **lower account activity** are higher risk
- ⚠️ Dataset is **imbalanced** — only ~20% of customers churned

---

## 🧠 Model Architecture

```
Input Layer  (11 features)
     ↓
Dense(16, activation='relu')
     ↓
Dropout(0.2)
     ↓
Dense(8, activation='relu')
     ↓
Dropout(0.2)
     ↓
Dense(1, activation='sigmoid')   ← Output: Churn Probability
```

**Training Configuration:**
- Optimizer: Adam
- Loss: Binary Crossentropy
- Batch Size: 32
- Early Stopping (patience=10)

---

## 📈 Results

| Metric | Score |
|--------|-------|
| **Accuracy** | ~86% |
| **ROC-AUC** | ~0.87 |
| **Precision (Churn)** | ~74% |
| **Recall (Churn)** | ~48% |

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
cd customer-churn-prediction
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook Customer_Churn_Prediction_ANN.ipynb
```

Or open directly in **Google Colab**:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Programming Language |
| TensorFlow / Keras | Deep Learning Framework |
| Scikit-learn | Preprocessing & Metrics |
| Pandas & NumPy | Data Manipulation |
| Matplotlib & Seaborn | Data Visualization |

---

## 📦 Requirements

```
tensorflow>=2.10
scikit-learn>=1.0
pandas>=1.3
numpy>=1.21
matplotlib>=3.4
seaborn>=0.11
```

---

## 🔮 Future Improvements

- [ ] Handle class imbalance using **SMOTE** or `class_weight`
- [ ] Add **Batch Normalization** layers
- [ ] Hyperparameter tuning with **Keras Tuner**
- [ ] Compare with **Random Forest**, **XGBoost**, **LightGBM**
- [ ] Add **SHAP values** for model explainability

---

## 👤 Author

**Uday Kumar**  
📧 your.email@example.com  
🔗 [LinkedIn] (https://www.linkedin.com/in/uday-kumar-4a7095380/) | [GitHub](https://github.com/udaykum-math)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

*⭐ If you found this project helpful, give it a star!*
