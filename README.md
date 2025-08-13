# Lead_Quality_Prediction_for_FicZon_Inc

## Project Overview
This project focuses on predicting the quality of sales leads for FicZon Inc, classifying them as High Potential or Low Potential. The goal is to help the sales team prioritize leads that are more likely to convert, improving efficiency and conversion rates.

The project involves Exploratory Data Analysis (EDA), data preprocessing, and building multiple machine learning classification models with hyperparameter tuning to achieve optimal performance.

---

## Objectives
1. Analyze historical lead data to identify patterns and factors affecting conversion.
2. Preprocess and clean data for machine learning model training.
3. Build and compare multiple ML models to predict lead quality.
4. Select the best-performing model for deployment.

---

## Dataset
The dataset contains lead-related information such as:
- Product ID – Product interest of the lead.
- Lead Source – Acquisition channels (e.g., call, live chat, website).
- Sales Agent – Assigned sales representative.
- Location – Geographic location of the lead.
- Lead Creation Date – Extracted Month, Day, Weekday features.
- Delivery Mode– Mode of product delivery.
- Lead Status – Target label (High Potential / Low Potential).

---

##  Methodology

### 1. Data Exploration & Insights
- 60% of interest concentrated in products with IDs **15, 18, 19**.
- 81% of leads approached via **calls, live chat, and website**.
- Sales Agents **4, 5, and 11** attended most leads.
- Bengaluru leads showed higher product interest.

### 2. Data Preprocessing
- Dropped irrelevant columns (mobile, email).
- Extracted **Month, Day, Weekday** from lead creation date.
- Handled **missing values**.
- **Scaling** numeric features.
- **Outlier detection & handling**.

### 3. Model Building
Implemented and compared:
- Logistic Regression
- Support Vector Classifier (SVC)
- K-Nearest Neighbors (KNN)
- Decision Tree & Random Forest
- XGBoost
- CatBoost
- LightGBM

### 4. Model Optimization
- Applied **Hyperparameter Tuning** using GridSearchCV/RandomizedSearchCV.
- Evaluated models using **Accuracy, Precision, Recall, and F1-score**.

---

## 📈 Results & Performance
- Best-performing model achieved high accuracy in predicting lead quality.
- Provided a ranked list of models based on evaluation metrics.
- Generated insights to improve lead targeting and sales efficiency.

---

## 💡 Skills & Tools Applied
- **Programming:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, CatBoost, LightGBM
- **Techniques:** EDA, Feature Engineering, Scaling, Outlier Handling, Missing Value Imputation
- **ML Concepts:** Classification, Model Evaluation, Hyperparameter Tuning, Lead Scoring
- **Visualization:** Matplotlib, Seaborn

