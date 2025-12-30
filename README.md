# 📞 Telecom Customer Churn Intelligence Platform
### Predictive Analytics for Customer Retention Optimization

A machine learning–driven analytics platform designed to **predict, analyze, and reduce customer churn** in the telecom industry.  
The solution combines **advanced modeling (XGBoost + SMOTE)** with **business intelligence dashboards** and a **live prediction interface** to support data-driven retention strategies.

---


![Telecom Customer Churn Intelligence Platform](./image.png)

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by telecom providers.  
This project builds an end-to-end **churn intelligence system** that helps organizations:

- Predict which customers are most likely to churn  
- Understand the key drivers behind churn behavior  
- Design targeted retention strategies backed by data  

The platform integrates **machine learning, explainability, and interactive analytics** to bridge the gap between technical modeling and business decision-making.

---

## 🚀 Key Capabilities

- **Churn Prediction Model**
  - XGBoost classifier with class imbalance handling using SMOTE
  - Achieved **~87% prediction accuracy**
- **Class Imbalance Handling**
  - Synthetic Minority Oversampling Technique (SMOTE)
- **Model Evaluation & Explainability**
  - ROC-AUC analysis
  - Feature importance ranking
- **Business Intelligence Dashboard**
  - Interactive Power BI dashboard for churn insights
- **Live Prediction Interface**
  - Web-based app for real-time churn prediction testing

---

## 📊 Dataset Summary

- **Number of Customers:** 7,043  
- **Region:** California, USA  
- **Time Period:** Q2 2023  
- **Target Variable:**  
  `Customer Status` → *Stayed*, *Churned*, *Joined*  


---

## 🧠 Modeling Approach

1. **Data Preparation**
   - Cleaning, encoding, and feature engineering
   - Handling categorical and numerical variables
2. **Class Imbalance Treatment**
   - Applied SMOTE to balance churn vs non-churn classes
3. **Model Training**
   - XGBoost classifier trained and tuned
4. **Evaluation**
   - Accuracy, ROC-AUC, and feature importance analysis
5. **Business Interpretation**
   - Translation of model outputs into actionable insights

---

## 💼 Business Value

The platform enables telecom providers to:

- Identify **high-risk churn segments**
- Prioritize **proactive retention campaigns**
- Optimize:
  - Contract structures
  - Service quality
  - Pricing and value-added offerings
- Reduce revenue loss caused by unexpected churn

---

## 📎 Demo & Visualizations

- 💻 **Live Prediction App:**  
  https://huggingface.co/spaces/jmine/Telecom_Customer_Churn_Intelligence  

---

## 🛠️ Technology Stack

- **Programming:** Python 3.10  
- **Data & Visualization:** Pandas, NumPy, Matplotlib, Seaborn  
- **Machine Learning:** XGBoost, imbalanced-learn (SMOTE)  
- **Business Intelligence:** Power BI  
- **Deployment / Demo:** Streamlit or Flask  

---

## 🔮 Future Improvements

- Add model comparisons using **LightGBM** and **CatBoost**
- Incorporate external customer behavior datasets
- Automate training and evaluation with **AutoML pipelines**
- Introduce explainability tools such as **SHAP**

---

## 📄 License

This project is released under the **MIT License**.

---

⭐ If you find this project useful, feel free to star the repository or contribute!
