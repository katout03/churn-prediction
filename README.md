# Predicting Customer Churn in the Telecommunication Industry 📉

##  Overview
[cite_start]The telecommunications industry is highly competitive, and retaining existing customers is significantly more cost-effective than acquiring new ones[cite: 41, 43]. [cite_start]The problem addressed in this project is the prediction of customer churn[cite: 45]. [cite_start]We aim to build a machine learning model that analyzes customer demographics, account information, and service usage to classify a customer as either "Likely to Churn" or "Likely to Stay"[cite: 46].

##  Objectives
* [cite_start]Perform Exploratory Data Analysis (EDA) to identify key factors driving churn[cite: 50].
* [cite_start]Preprocess the data (handling missing values, encoding, and scaling)[cite: 51].
* [cite_start]Address the class imbalance problem using SMOTE[cite: 52].
* [cite_start]Build and compare multiple machine learning models to find the best fit for our business context[cite: 53].

##  Dataset
* [cite_start]**Source:** Kaggle (Telco Customer Churn)[cite: 56].
* [cite_start]**Size:** 7,043 rows and 21 columns (20 predictors + 1 target variable)[cite: 58, 59].
* [cite_start]**Target Variable:** `Churn` (Binary: "Yes" or "No")[cite: 60].

##  Methodology & Preprocessing
1. [cite_start]**Data Cleaning:** Handled missing values in the `TotalCharges` column and removed the irrelevant `customerID` column[cite: 66, 68].
2. [cite_start]**Encoding:** Applied Label Encoding for the target variable and One-Hot Encoding for categorical features to avoid introducing an artificial order[cite: 70].
3. [cite_start]**Scaling:** Used `StandardScaler` for numerical features (`tenure`, `MonthlyCharges`, `TotalCharges`)[cite: 71].
4. [cite_start]**Handling Class Imbalance:** The dataset was heavily imbalanced (~73% No Churn vs. ~27% Yes Churn)[cite: 79]. [cite_start]We applied **SMOTE** (Synthetic Minority Over-sampling Technique) on the training data to prevent model bias[cite: 75, 80].

##  Machine Learning Models
[cite_start]We implemented and compared five supervised learning algorithms[cite: 88]:
* [cite_start]Logistic Regression [cite: 89]
* [cite_start]Decision Tree Classifier [cite: 93]
* [cite_start]Random Forest Classifier [cite: 97]
* [cite_start]Support Vector Machine (SVM) [cite: 101]
* [cite_start]K-Nearest Neighbors (KNN) [cite: 104]

##  Results & Performance
Given the business context of identifying churning customers, **Recall** (Sensitivity) is the most critical metric. [cite_start]Missing a churner (False Negative) is more costly to the company than falsely flagging a loyal customer (False Positive)[cite: 110, 111].

| Model | Accuracy | Recall (Churn Class) | F1-Score |
| :--- | :--- | :--- | :--- |
| **Logistic Regression** | ~75% | ~80% | ~0.63 |
| **Decision Tree** | ~73% | ~53% | ~0.50 |
| **Random Forest** | ~79% | ~58% | ~0.58 |
| **SVM** | ~76% | ~78% | ~0.63 |
| **KNN** | ~71% | ~73% | ~0.57 |

[cite_start]*Note: Data derived from the project's performance comparison[cite: 113].*

[cite_start]**Conclusion:** Logistic Regression and SVM achieved the highest Recall (~80%)[cite: 115]. [cite_start]**Logistic Regression** was chosen as the most suitable model for this specific problem due to its high Recall and computational efficiency[cite: 122]. [cite_start]Key drivers of churn identified include high monthly charges and short-term contracts[cite: 124].

## 👥 Authors
* [cite_start]Osama Alhasan [cite: 1]
* [cite_start]Zaid Katout [cite: 1]
