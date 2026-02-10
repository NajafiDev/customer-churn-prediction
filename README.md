
# 🎵 Customer Churn Prediction for Music Subscription Service

## 📌 Project Overview
Customer cancellation (churn) is a critical problem for subscription-based
music platforms. Retaining existing customers is often more cost-effective
than acquiring new ones.

The goal of this project is to **predict which customers are most likely to
cancel their subscription** using **supervised machine learning techniques**
based on **the past three months of customer data**, including subscription
details and listening history.

---

## 🎯 Objective
- Identify customers at high risk of cancellation
- Help the business take proactive retention actions
- Build a reliable churn prediction model using historical data

---

## 📊 Dataset Description
The dataset contains customer-level data collected over the past three months,
including:

- Subscription type (e.g., monthly, yearly)
- Listening behavior and engagement metrics
- Account activity history
- Cancellation status (target variable)


---

## 🧠 Machine Learning Approach
This project uses **supervised learning** to model customer churn.

### Models Implemented
- Logistic Regression (baseline model)
- Random Forest Classifier

---

## ⚙️ Workflow
1. Data loading and preprocessing  
2. Exploratory Data Analysis (EDA)  
3. Feature engineering and encoding  
4. Model training and validation  
5. Performance evaluation  
6. Business insight extraction  

---

## 📈 Model Evaluation
The models are evaluated using:
- Accuracy
- Precision & Recall
- ROC-AUC Score
- Confusion Matrix

The final model demonstrates strong performance in identifying customers
likely to cancel their subscription.

---

## 💡 Key Insights

- Discounted users exhibit a higher probability of cancellation, suggesting
  discounts may be reactive rather than preventive
- Customers with frequent listening sessions are significantly more likely
  to remain subscribed
- Heavy consumption of pop music is associated with higher churn rates
- Podcast listening behavior does not show a strong relationship with
  subscription cancellation
- Customers who received discounts show a higher likelihood of cancellation  
- Higher numbers of listening sessions are associated with lower churn  
- Increased consumption of pop music correlates with higher cancellation rates  
- Podcast listening behavior appears to have little impact on churn

---

## 🛠 Tech Stack
- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook

---

## 📁 Project Structure
```

customer-churn-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── customer_churn_prediction.ipynb
│
└── README.md

```
---

## 📌 Business Recommendations

- Focus retention efforts on increasing early engagement rather than
  offering reactive discounts
- Encourage frequent listening through personalized playlists
- Reevaluate pop music recommendations for users with declining engagement


---

## 🚀 Future Improvements
- Add advanced models such as XGBoost or LightGBM
- Incorporate time-series behavior analysis
- Deploy the model as a REST API
- Build an interactive dashboard for business users


---


## 📬 Contact

For questions, feedback, or collaboration, feel free to reach out via GitHub or LinkedIn.


---



