# Supervised Learning (Classification & Regression)

## 📊 Project Overview

This repository contains two comprehensive machine learning projects implementing supervised learning techniques for both **classification** and **regression** tasks. The projects demonstrate end-to-end machine learning workflows including data exploration, preprocessing, feature engineering, model selection, hyperparameter tuning, and performance evaluation.

**Author:** Kaung Myat San \
**Institution:** Singapore Polytechnic  
**Date:** November 2024

---

## 🎯 Project Components

### Part 1: Classification - Predicting Machine Fault Status
**Notebook:** `CA1_Part1.ipynb`  
**Dataset:** `factory_data.csv`

#### Problem Statement
Build a classification model to predict whether a machine is working properly or faulty based on various operational parameters. The focus is on quality control, specifically minimizing **False Negatives** (machines predicted as working but actually faulty) while maximizing **True Positives** (correctly identifying faulty machines).

#### Key Features
- **Unique ID**: Unique identifier
- **Product ID**: Product identifier with categorical patterns
- **Quality**: Machine quality levels (Low, Medium, High)
- **Ambient Temperature**: Environmental temperature
- **Process Temperature**: Operating temperature
- **Rotation Speed**: Machine rotation speed (rpm)
- **Torque**: Rotational force (Nm)
- **Tool Wear**: Tool usage time
- **Machine Status**: Target variable (0=Normal, 1=Abnormal)

#### Methodology
- **Data Preprocessing**: Handling categorical variables, feature engineering
- **Feature Selection**: Recursive Feature Elimination (RFE) with Lasso regression
- **Models Tested**:
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Decision Tree Classifier
  - Naive Bayes (Gaussian)
  - Support Vector Machine (SVM)
  - Random Forest Classifier
  - Stacking Classifier
- **Evaluation Metrics**: Precision, Recall, F1-Score, Confusion Matrix, ROC Curve

### Part 2: Regression - Predicting House Prices
**Notebook:** `CA1_Part2.ipynb`  
**Dataset:** `housing_price_data.csv`

#### Problem Statement
Predict house prices based on various property features and characteristics to assist in real estate valuation and decision-making.

#### Key Features
- **House ID**: Unique house identifier
- **City**: Location of the house
- **House Area**: Property area (sqm)
- **Number of Bedrooms**: Bedroom count
- **Number of Toilets**: Toilet/bathroom count
- **Stories**: Number of floors
- **Renovation Status**: Property condition (Furnished, Semi-Furnished, Unfurnished)
- **Price**: Target variable (house price in dollars)

#### Methodology
- **Exploratory Data Analysis**: Comprehensive visualization and statistical analysis
- **Data Preprocessing**: Categorical encoding, feature scaling
- **Feature Selection**: Recursive Feature Elimination (RFE)
- **Data Transformation**: Log transformation to handle skewed price distribution
- **Models Tested**:
  - Linear Regression
  - Lasso Regression
  - Ridge Regression
  - Decision Tree Regressor
  - Random Forest Regressor
  - Gradient Boosting Regressor
  - Stacking Regressor
- **Evaluation Metrics**: R² Score, RMSE, MAPE

---

## 🛠️ Technologies & Libraries

### Core Libraries
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **scipy**: Statistical analysis

### Machine Learning
- **scikit-learn**: ML algorithms and utilities
  - Model selection and evaluation
  - Preprocessing and feature selection
  - Cross-validation and grid search
  - Performance metrics

### Specific Techniques
- **Imputation**: KNN Imputer for missing values
- **Scaling**: StandardScaler for feature normalization
- **Feature Selection**: Recursive Feature Elimination (RFE)
- **Hyperparameter Tuning**: GridSearchCV with K-Fold cross-validation
- **Ensemble Methods**: Stacking, Random Forest, Gradient Boosting

---

## 📈 Key Insights & Results

### Classification Project (Machine Fault Detection)
- Successfully identified key features influencing machine failure
- Implemented quality control focus with emphasis on reducing false negatives
- Compared multiple classification algorithms with comprehensive evaluation
- Achieved optimal performance through ensemble methods and hyperparameter tuning

### Regression Project (House Price Prediction)
- Conducted thorough exploratory data analysis revealing price-feature relationships
- Successfully handled skewed target variable through log transformation
- Identified optimal feature sets for price prediction
- Demonstrated superior performance of ensemble methods over individual models

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib scikit-learn scipy
```

### Running the Projects
1. Clone the repository
2. Ensure datasets (`factory_data.csv`, `housing_price_data.csv`) are in the project directory
3. Open and run the Jupyter notebooks:
   - `CA1_Part1.ipynb` for classification tasks
   - `CA1_Part2.ipynb` for regression tasks

---

## 📁 Project Structure
```
Supervised Learning (AIML)/
├── CA1_Part1.ipynb          # Classification notebook
├── CA1_Part2.ipynb          # Regression notebook
├── factory_data.csv         # Factory machine dataset
├── housing_price_data.csv   # House pricing dataset
├── meta data.txt            # Dataset descriptions
├── README.md                # This file
└── Slides.pdf               # Project presentation
```

---

## 🎓 Learning Outcomes

This project demonstrates proficiency in:
- **Supervised Learning**: Both classification and regression techniques
- **Data Preprocessing**: Handling categorical data, missing values, and feature scaling
- **Feature Engineering**: Selection and transformation techniques
- **Model Evaluation**: Comprehensive performance assessment using multiple metrics
- **Hyperparameter Tuning**: Systematic optimization using grid search
- **Ensemble Methods**: Advanced techniques for improved performance
- **Data Visualization**: Effective communication of insights through plots and charts

---

## 📊 Performance Summary

### Classification Metrics
- Focus on minimizing False Negatives for quality control
- Comprehensive evaluation using Precision, Recall, F1-Score
- ROC Curve analysis for threshold optimization

### Regression Metrics
- R² Score for variance explanation
- RMSE for prediction accuracy assessment
- MAPE for percentage-based error evaluation
- Actual vs. Predicted scatter plots for visual assessment

This project showcases a complete machine learning workflow from data exploration to model deployment, demonstrating best practices in supervised learning for both classification and regression tasks.