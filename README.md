# Predicting Type-2 Diabetes Using Machine Learning

This project compares multiple machine learning models for predicting Type-2 diabetes using a 100k-row clinical dataset.
## Dataset
The dataset used in this project can be downloaded from Kaggle:  
        https://www.kaggle.com/datasets/ziya07/diabetes-clinical-dataset100k-rows


## Models Included
- Logistic Regression  
- LDA  
- Naive Bayes  
- KNN  
- Lasso / Ridge  
- CART  
- Random Forest  
- XGBoost  

## Workflow
1. Exploratory Data Analysis  
2. Data preprocessing (scaling + SMOTE)  
3. Model training with cross-validation  
4. Performance evaluation (ROC-AUC, F1, etc.)  
5. SHAP feature importance  

## Dataset
The dataset used in this project can be downloaded from Kaggle:  
👉 https://www.kaggle.com/datasets/ziya07/diabetes-clinical-dataset100k-rows

## How to Run
Install required packages:
```r
install.packages(c("tidyverse","tidymodels","themis","glmnet",
                   "ranger","xgboost","naivebayes","kknn","vip"))
