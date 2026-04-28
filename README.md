# Explainable-Bias-Aware-Heart-Disease-Risk-Intelligence-Early-Detection-Framework
## 📌 Overview
This project is an end-to-end **Data Analytics + Machine Learning solution** designed to analyze and predict heart disease risk using health and lifestyle factors.

The goal is to:
- Identify key factors influencing heart disease
- Build a predictive model for early detection
- Provide actionable insights through an interactive dashboard

---

## 🎯 Problem Statement
Heart disease is one of the leading causes of death globally. Early detection is difficult using traditional methods, especially when symptoms are not obvious.

This project aims to solve this by:
- Using data-driven analysis
- Building a predictive model
- Identifying high-risk individuals

---

## 📊 Dataset Information
- Dataset Size: **~319,000 records**
- Target Variable: **HeartDisease (Yes/No)**
- Key Features:
  - AgeCategory
  - BMI
  - Smoking
  - Diabetic
  - PhysicalActivity
  - GenHealth
  - SleepTime
  - and more...

⚠️ Note:
The dataset is **imbalanced (~8.5% disease cases)**, which reflects real-world healthcare scenarios.

---

## 🧹 Data Preprocessing
- Handled categorical variables using encoding
- Converted Yes/No features into binary format
- Created dummy variables for multi-category features
- Ensured clean and structured dataset for modeling

---

## ⚖️ Handling Imbalanced Data
- Dataset contains only ~8.5% heart disease cases
- Accuracy was avoided as a primary metric
- Focused on:
  - **Recall**
  - **F1-score**
- Applied:
  - Class weighting
  - Threshold tuning

---

## 🤖 Machine Learning Model

### 🔹 Model Used:
- **XGBoost Classifier**

### 🔹 Why XGBoost?
- Handles non-linear relationships
- Works well with imbalanced data
- Provides better recall performance

### 🔹 Model Workflow:
- Train-test split
- Model training
- Prediction using probability
- Threshold optimization

---

## 📈 Model Performance

| Metric     | Value |
|-----------|------|
| Recall     | ~0.87 |
| Precision  | ~0.18 |
| F1-score   | ~0.30 |

## 📊 Key Insights & Recommendations

### 🔍 Key Insights

- **Age is the strongest risk factor**  
  Heart disease risk increases significantly after age 65, with the highest cases observed in older populations.

- **Smoking significantly increases risk**  
  Smokers show a much higher likelihood of heart disease compared to non-smokers.

- **Diabetes is a major contributing factor**  
  Diabetic individuals have a significantly higher disease rate, making it one of the most critical medical indicators.

- **General health strongly correlates with disease**  
  Individuals reporting poor or fair health have the highest probability of heart disease.

- **Physical activity reduces risk**  
  Active individuals show noticeably lower heart disease rates compared to inactive individuals.

- **Hidden risk exists even in “healthy” individuals**  
  Some individuals with normal BMI, non-smoking habits, and no diabetes still developed heart disease, indicating deeper factors like age, genetics, or lifestyle.

- **High-risk group identified**  
  Elderly individuals who smoke and are diabetic form the most vulnerable group.

---

### 💡 Recommendations

- **Promote healthy lifestyle habits**
  - Avoid smoking to significantly reduce heart disease risk
  - Engage in regular physical activity to improve cardiovascular health

- **Focus on early screening for high-risk individuals**
  - Elderly individuals and diabetic patients should undergo regular health check-ups

- **Improve general health awareness**
  - Encourage preventive healthcare and regular monitoring of health conditions

- **Use predictive models for early detection**
  - Data-driven models can help identify hidden risks even in seemingly healthy individuals

- **Encourage personalized healthcare strategies**
  - Tailor prevention strategies based on age, lifestyle, and medical history

---

### 🎯 Final Insight

> Heart disease is influenced by a combination of lifestyle, medical conditions, and age.  
> While some risk factors are visible, others remain hidden — making predictive modeling essential for early detection and prevention.

---

## 🎚️ Threshold Optimization
- Default threshold (0.5) was not effective
- Adjusted threshold to improve recall
- Achieved better detection of high-risk patients

---

## 📊 Data Analysis & Insights

### 🔥 Key Findings:
- Risk increases significantly with age (65+)
- Smokers have higher heart disease risk
- Diabetic individuals show strong correlation with disease
- Poor general health is a major indicator
- Physical activity reduces risk

---

### 🧠 Advanced Insight:
> Even individuals with normal BMI, non-smoking habits, and no diabetes showed heart disease — indicating hidden risk factors like age or genetics.

---

### 🚨 High-Risk Group Identified:
> Elderly + Smokers + Diabetic individuals represent the highest-risk population

---

## 📊 Dashboard

### 📌 Features:
- Heart disease distribution
- Age-based risk analysis
- Smoking & diabetes impact
- General health insights
- High-risk group identification

---

### 📸 Dashboard Preview:

![image_alt](https://github.com/nikhilp236/Explainable-Bias-Aware-Heart-Disease-Risk-Intelligence-Early-Detection-Framework/blob/main/heart%20risk%20dis.png)


---

## 🛠️ Tech Stack
- Python (Pandas, NumPy, Scikit-learn)
- XGBoost
- SQL (Data Analysis)
- Power BI (Dashboard)
- Streamlit (Deployment)

---

## 🚀 Deployment
- Model deployed using **Streamlit**
- User can input health parameters
- Model predicts:
  - Risk probability
  - Final classification (High/Low Risk)

---

## 💡 Key Learnings
- Handling imbalanced datasets effectively
- Importance of Recall in healthcare problems
- Trade-off between precision and recall
- Feature importance and explainability (SHAP & LIME)

---

## 🔮 Future Improvements
- Add more medical features (BP, cholesterol)
- Improve precision without losing recall
- Deploy as real-time healthcare application

---

## 📌 Conclusion
This project demonstrates how **data analytics + machine learning** can be used to:
- Identify risk patterns
- Support early detection
- Assist healthcare decision-making

---

## 👨💻 Author
**Nikhil Pratap**

---

## ⭐ If you found this useful, consider giving a star!
