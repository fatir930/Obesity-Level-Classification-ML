# Obesity-Level-Classification-ML
A comparative study of KNN, Logistic Regression, and MLP Neural Networks to classify obesity levels based on lifestyle and biological factors. Features EDA, SMOTE for class imbalance, and a high-accuracy Neural Network implementation.
# Comparative Analysis of Machine Learning Models for Obesity Level Classification

## 📌 Project Overview
The goal of this project is to develop an AI classification system that predicts an individual's obesity level based on their physical condition, eating habits, and family history. This study addresses a multi-class classification problem by analyzing 2,110 samples across 17 lifestyle and biological features.

## 🔎 Key Methodology

### 1. Data Pre-processing
* **Handling Missing Values:** Applied mathematical mean for continuous features like daily water intake (CH2O) and mathematical mode for categorical features like Gender.
* **Feature Encoding:** Used **Label Encoding** for categorical strings and handled ordinal features (e.g., CAEC) to preserve their natural order.
* **Feature Scaling:** Implemented **StandardScaler** after the train-test split to prevent data leakage and ensure uniform feature importance.
* **Imbalance Treatment:** Utilized **SMOTE oversampling** to balance classes, particularly for underrepresented categories like "Insufficient Weight."

### 2. Exploratory Data Analysis (EDA)
* Identified **Weight** and **Family History** as the strongest predictors of obesity levels.
* Discovered that **Obesity Type III** is almost exclusively found in females and is more frequent in young adults (ages 18-25).
* Observed that high-caloric food consumption (**FAVC**) and eating between meals (**CAEC**) significantly correlate with higher obesity classes.



---

## 🤖 Models Evaluated
I conducted a comparative analysis of the following models using a stratified 80/20 train-test split:

* **K-Nearest Neighbors (KNN):** Optimized with $k=3$ using the elbow method and distance-based weighting.
* **Logistic Regression:** Implemented with a multinomial loss function for multi-class support.
* **Neural Network (MLP):** Configured with two hidden layers (100 and 50 neurons) to capture non-linear interactions.



---

## 📊 Results & Insights

| Model | Performance Highlight |
| :--- | :--- |
| **Neural Network (MLP)** | **Top Performer: AUC 1.0** |
| **Logistic Regression** | AUC 0.99 |
| **K-Nearest Neighbors** | AUC 0.94 |

### Why the Neural Network won:
The **Neural Network (MLP)** outperformed traditional models because it identifies complex combinations of habits (e.g., high-caloric intake + low physical activity) rather than considering features separately. Traditional linear models struggle with the non-linear boundaries found in multi-factorial health data.



---

## 🛠️ Tools Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn

---

## 🎓 Academic Context
This project was developed as part of the **CSE-422 Course** at **BRAC University**.
