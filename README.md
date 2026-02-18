# 📊 Telecom Customer Churn Prediction & Risk Scoring System

## 📌 1. Business Problem

Customer churn represents a major financial risk for telecom companies. 
Acquiring a new customer costs significantly more than retaining an existing one.

The objective of this project is to:
- Analyze churn behavior
- Identify key churn drivers
- Build a predictive model
- Create a Customer Risk Score system
- Provide actionable business recommendations

---

## 📂 2. Dataset Description

The dataset contains telecom customer information including:

### Customer Information
- Gender
- SeniorCitizen
- Partner
- Dependents
- Tenure

### Services
- PhoneService
- InternetService
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport
- StreamingTV
- StreamingMovies

### Contract & Payment
- Contract Type (Month-to-month, One year, Two year)
- PaperlessBilling
- PaymentMethod
- MonthlyCharges
- TotalCharges

### Target Variable
- Churn (Yes / No)

---

## 🔎 3. Exploratory Data Analysis (EDA)

Key Findings:

- 📉 Month-to-month contracts have significantly higher churn rate.
- 🌐 Fiber optic customers show higher churn compared to DSL users.
- 💳 Electronic check payment method is strongly associated with churn.
- ⏳ Customers with low tenure are more likely to leave.
- 💰 Higher monthly charges correlate with increased churn risk.

These insights guided feature selection and business strategy.

---

## 🧹 4. Data Preprocessing

- Handled missing values
- Converted categorical variables using encoding
- Scaled numerical features
- Split dataset into training and testing sets

Train/Test Split:
- 80% Training
- 20% Testing

---

## 🤖 5. Model Building

### Model Used:
Logistic Regression

Why Logistic Regression?
- Interpretable
- Efficient
- Suitable for binary classification
- Provides probability outputs for risk scoring

---

## 📊 6. Model Performance

Evaluation Metrics:

- ROC-AUC Score: **0.83**
- Confusion Matrix
- Classification Report

The ROC-AUC score of 0.83 indicates strong predictive capability.

The model effectively distinguishes between churn and non-churn customers.

---

## 🎯 7. Customer Risk Score System

Instead of only predicting churn (Yes/No), a probability-based risk scoring system was developed.

Risk Categories:

- 🟢 Low Risk
- 🟡 Medium Risk
- 🔴 High Risk

### Results:

- 502 customers classified as High Risk
- Represents 7.12% of total customers

This segmentation allows targeted retention strategies instead of mass campaigns.

---

## 💼 8. Business Impact & Recommendations

Based on model insights:

### 🎯 Target High-Risk Customers
- Offer promotional discounts (first 3 months)
- Provide contract upgrade incentives

### 📅 Encourage Long-Term Contracts
- Offer better internet speed for 2–3 year contracts
- Provide visual marketing incentives

### 🎓 Student-Oriented Offers
- Special internet packages for high-consumption users
- Discount bundles for young customers

### 💳 Reduce Electronic Check Usage
- Encourage automatic payment methods with small incentives

---

## 🛠 9. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📈 10. Project Structure

customer-churn-analysis-telecom/
│
├── customer-churn-analysis.ipynb
├── README.md
└── (dataset not included for privacy reasons)

---

## 🚀 11. Key Takeaways

- Churn prediction can significantly improve retention strategy.
- Risk scoring is more powerful than simple binary prediction.
- Data-driven targeting reduces unnecessary marketing costs.
- Even a simple logistic regression model can provide strong business value.

---

## 👩‍💻 Author

Salma Bejtit  
Aspiring Data Analyst | Machine Learning Enthusiast

