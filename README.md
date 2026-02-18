# 📊 Telco Customer Churn Prediction using Machine Learning

## 🚀 Project Overview

Customer churn is one of the biggest challenges in the telecom industry. Retaining existing customers is significantly more cost-effective than acquiring new ones.

This project applies data analysis and machine learning techniques to predict customer churn and identify key factors driving customer attrition.

The goal is to transform raw customer data into actionable business insights that can support proactive retention strategies.

---

## 🎯 Objectives

- Analyze telecom customer behavior patterns
- Identify key drivers influencing churn
- Build and compare multiple machine learning models
- Evaluate model performance using classification metrics
- Provide business-focused recommendations

---

## 📂 Dataset Information

- 📌 Total Records: 7,043 customers  
- 📌 Features: 21  
- 📌 Target Variable: Churn (Yes/No)  
- 📌 Churn Rate: ~26%  

### Feature Categories:
- Demographics (Gender, Senior Citizen, Partner, Dependents)
- Account Information (Tenure, Contract Type, Payment Method)
- Services (Internet, Online Security, Tech Support, Streaming)
- Billing (Monthly Charges, Total Charges)

---

## 🔍 Exploratory Data Analysis (EDA)

Key insights from data exploration:

- 📉 Customers with month-to-month contracts show significantly higher churn rates.
- 🔐 Lack of online security and tech support increases churn probability.
- ⏳ Longer tenure strongly reduces likelihood of churn.
- 💳 Certain payment methods correlate with higher churn behavior.

Visualizations include:
- Churn distribution plots
- Contract type vs churn analysis
- Correlation heatmaps
- Feature importance charts

---

## 🤖 Machine Learning Models Used

The following classification models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting (Best Performing)

---

## 📊 Model Performance

| Model                | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|----------------------|----------|-----------|--------|----------|---------|
| Logistic Regression  | 0.79     | 0.73      | 0.68   | 0.70     | 0.80    |
| Random Forest        | 0.85     | 0.81      | 0.78   | 0.79     | 0.88    |
| Gradient Boosting    | 0.86     | 0.82      | 0.80   | 0.81     | 0.89    |

✅ Gradient Boosting achieved the highest ROC-AUC score and demonstrated strong recall performance, making it effective for identifying high-risk customers.

---

## 📈 Business Insights & Impact

This model enables telecom companies to:

- Identify high-risk customers before churn occurs
- Design targeted retention campaigns
- Offer personalized promotions
- Optimize contract strategies
- Improve customer lifetime value

Even a small reduction (1–2%) in churn rate can result in substantial revenue savings.

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📌 Future Improvements

- Hyperparameter optimization using GridSearchCV
- SHAP-based model explainability
- Handling class imbalance using SMOTE
- Deployment via Flask API
- Real-time churn scoring integration

---

## 👤 Author

Sanjeevani Mishra  
---

⭐ If you found this project useful, consider giving it a star!
