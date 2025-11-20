Below is a **clean, polished, fully formatted README.md** that you can **directly copy-paste into GitHub** with no modifications needed.

---

# Predicting Type-2 Diabetes Using Machine Learning

### *A Comparative Study of Nine Classification Algorithms*

**Author:** Sunny Liu
**Course:** CAP 5765 – Computational Data Analysis
**Institution:** Florida Polytechnic University

---

## 📌 Project Overview

This project presents a full machine-learning workflow for predicting **Type-2 diabetes** using a structured clinical dataset.
A total of **nine supervised learning algorithms** were implemented and compared under a standardized experimental framework using the **tidymodels** ecosystem.

The study evaluates each model’s predictive performance, calibration, interpretability, and robustness, and includes advanced explainability methods such as **SHAP values**.

---

## 📂 Repository Structure

```
├── data/
│   └── diabetes.csv                # Dataset (or link placeholder)
│
├── scripts/
│   ├── 01_EDA.R                    # Exploratory Data Analysis
│   ├── 02_Preprocessing.R          # Data cleaning & SMOTE
│   ├── 03_Modeling.R               # Model training & tuning
│   ├── 04_Evaluation.R             # Metrics, ROC, PR, calibration
│   ├── 05_SHAP_Analysis.R          # SHAP value explainability
│   └── utils.R                     # Helper functions
│
├── results/
│   ├── metrics_table.csv           # Full comparison table
│   ├── confusion_matrices/         # Confusion matrix images
│   ├── calibration_plots/          # Calibration curves
│   ├── shap_plots/                 # SHAP importance plots
│   └── figures/                    # ROC & PR curves
│
├── report/
│   └── Final_Report_IEEE.pdf       # Final IEEE-format report
│
└── README.md                       # Project documentation
```

---

## 📊 Dataset Description

This project uses a diabetes prediction dataset containing clinical features such as:

* Glucose level
* BMI
* Age
* Blood pressure
* Insulin
* Skin thickness

**Target variable**

* `1` = Diabetes
* `0` = No diabetes

If the dataset cannot be uploaded to GitHub, a URL or instructions will be provided.

---

## 🤖 Models Implemented

### **Linear Models**

* Logistic Regression
* Linear Discriminant Analysis (LDA)

### **Probabilistic**

* Naive Bayes

### **Distance-Based**

* K-Nearest Neighbors (KNN)

### **Regularized Models**

* Lasso Regression
* Ridge Regression

### **Tree-Based**

* CART (Classification Tree)

### **Ensemble Models**

* Random Forest
* XGBoost

All model training, cross-validation, and hyperparameter tuning were done using **tidymodels**.

---

## 🛠 Methodology

### **1. Data Preprocessing**

* Removal of invalid values
* Standardization of numerical features
* Train–test split (80/20)
* Class imbalance handled using **SMOTE**

### **2. Model Training**

* 10-fold cross-validation
* Hyperparameter tuning with `tune_grid()`
* Model comparison based on average resampling metrics

### **3. Evaluation Metrics**

* ROC-AUC
* Precision-Recall AUC
* Accuracy
* Precision / Recall
* F1 Score
* Confusion Matrix
* Calibration curves

### **4. Explainability**

* SHAP global importance
* SHAP beeswarm plots
* CART decision tree visualization

---

## 📈 Key Findings

* **XGBoost** and **Random Forest** achieved the best predictive performance across most metrics.
* **Logistic Regression** performed strongly with high interpretability.
* **Lasso and Ridge** were effective for reducing overfitting and revealing key features.
* **KNN** and **Naive Bayes** were less effective due to dataset structure.
* Calibration showed tree-based models tended to be slightly overconfident but still usable after recalibration.

For full results, refer to:
➡️ `report/Final_Report_IEEE.pdf`

---

## ▶️ How to Run the Project

### **1. Clone this repository**

```bash
git clone https://github.com/YOUR_USERNAME/diabetes-classification.git
cd diabetes-classification
```

### **2. Install required R packages**

```r
install.packages(c(
  "tidyverse", "tidymodels", "janitor", "skimr", "DataExplorer",
  "corrplot", "themis", "naivebayes", "kknn", "glmnet",
  "rpart", "rpart.plot", "ranger", "xgboost", "vip",
  "iml", "shapviz"
))
```

### **3. Run the analysis scripts**

```r
source("scripts/01_EDA.R")
source("scripts/02_Preprocessing.R")
source("scripts/03_Modeling.R")
source("scripts/04_Evaluation.R")
source("scripts/05_SHAP_Analysis.R")
```

---

## 📘 Final Report

The complete academic paper in IEEE conference format is available at:

➡️ **`report/Final_Report_IEEE.pdf`**

---

## 📜 License

This project is released under the **MIT License**.
You are free to reuse and adapt the code with proper citation.

---

## 📧 Contact

For questions, suggestions, or collaboration inquiries:
**📨 [liusunny5000@gmail.com](mailto:liusunny5000@gmail.com)**

---

If you want, I can also generate:
✅ A **Chinese version**
✅ GitHub badges (build, license, stars, etc.)
✅ A project logo
✅ GitHub Pages documentation site

Would you like any of these?
