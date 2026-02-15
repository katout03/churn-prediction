# Predicting Customer Churn in the Telecommunication Industry 📉

## 📖 Overview
The telecommunications industry is highly competitive, and retaining existing customers is significantly more cost-effective than acquiring new ones. The problem addressed in this project is the prediction of customer churn. We aim to build a machine learning model that analyzes customer demographics, account information, and service usage to classify a customer as either "Likely to Churn" or "Likely to Stay".

## 🎯 Objectives
* Perform Exploratory Data Analysis (EDA) to identify key factors driving churn.
* Preprocess the data (handling missing values, encoding, and scaling).
* Address the class imbalance problem using SMOTE.
* Build and compare multiple machine learning models to find the best fit for our business context.

## 📊 Dataset
* **Source:** Kaggle (Telco Customer Churn).
* **Size:** 7,043 rows and 21 columns (20 predictors + 1 target variable).
* **Target Variable:** `Churn` (Binary: "Yes" or "No").

## 🛠️ Methodology & Preprocessing
1. **Data Cleaning:** Handled missing values in the `TotalCharges` column and removed the irrelevant `customerID` column.
2. **Encoding:** Applied Label Encoding for the target variable and One-Hot Encoding for categorical features to avoid introducing an artificial order.
3. **Scaling:** Used `StandardScaler` for numerical features (`tenure`, `MonthlyCharges`, `TotalCharges`).
4. **Handling Class Imbalance:** The dataset was heavily imbalanced (~73% No Churn vs. ~27% Yes Churn). We applied **SMOTE** (Synthetic Minority Over-sampling Technique) on the training data to prevent model bias.

## 🤖 Machine Learning Models
We implemented and compared five supervised learning algorithms:
* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)

## 🏆 Results & Performance
Given the business context of identifying churning customers, **Recall** (Sensitivity) is the most critical metric. Missing a churner (False Negative) is more costly to the company than falsely flagging a loyal customer (False Positive).

| Model | Accuracy | Recall (Churn Class) | F1-Score |
| :--- | :--- | :--- | :--- |
| **Logistic Regression** | ~75% | ~80% | ~0.63 |
| **Decision Tree** | ~73% | ~53% | ~0.50 |
| **Random Forest** | ~79% | ~58% | ~0.58 |
| **SVM** | ~76% | ~78% | ~0.63 |
| **KNN** | ~71% | ~73% | ~0.57 |

*Note: Data derived from the project's performance comparison.*

**Conclusion:** Logistic Regression and SVM achieved the highest Recall (~80%). **Logistic Regression** was chosen as the most suitable model for this specific problem due to its high Recall and computational efficiency. Key drivers of churn identified include high monthly charges and short-term contracts.

## 👥 Authors
* Osama Alhasan
* Zaid Katout
