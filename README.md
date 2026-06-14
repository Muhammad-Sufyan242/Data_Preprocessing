# Data_Preprocessing
End-to-end data preprocessing project for customer churn analysis. Covers data cleaning, missing value treatment, feature engineering, one-hot encoding, standard scaling, feature importance analysis, and preparation of high-quality datasets for machine learning models.
Data Preprocessing for Customer Churn Prediction
**Overview**

This project demonstrates a complete data preprocessing pipeline for customer churn prediction. The goal is to transform raw customer data into a clean, structured, and machine-learning-ready dataset using industry-standard data preprocessing techniques.

Project Objectives
Clean and prepare raw customer data
Handle missing values
Perform exploratory data analysis (EDA)
Apply feature engineering techniques
Encode categorical variables
Scale numerical features
Select important features for machine learning
Prepare data for churn prediction models
Dataset Features

_The dataset contains customer-related information such as:_

CustomerID
Age
Gender
Tenure
Usage Frequency
Support Calls
Payment Delay
Total Spend
Last Interaction
Subscription Type
Contract Length
Churn
Data Preprocessing Steps
**1. Data Cleaning**
Removed duplicate records
Checked data types
Handled missing values
**2. Exploratory Data Analysis (EDA)**
Distribution analysis
Count plots
Correlation analysis
Outlier detection
**3. Feature Engineering**
Age Group Creation

Created age categories:

18–30
31–40
41–60
61+
Tenure Categorization

Created customer lifecycle categories:

Early-stage (0–6 months)
Mid-stage (7–12 months)
Established (13–24 months)
Loyal (>24 months)
Support Level Creation

Generated support-level categories based on support call frequency.

**4. Encoding**

Applied One-Hot Encoding on categorical features:

Subscription Type
Contract Length
Age Group
Tenure Category
Support Level
**5. Feature Scaling**

Applied StandardScaler on numerical features:

Usage Frequency
Payment Delay
Total Spend
Last Interaction
**6. Feature Selection**

Feature importance analysis was performed using Random Forest.

Top predictive features:

Payment Delay
Support Calls
Usage Frequency
Gender
Tenure
Total Spend
Age
Last Interaction
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Machine Learning Readiness

The final dataset is fully prepared for machine learning algorithms such as:

Logistic Regression
Decision Tree
Random Forest
XGBoost
Support Vector Machine (SVM)
Results

The preprocessing pipeline successfully transformed raw customer data into a high-quality dataset suitable for customer churn prediction and further machine learning analysis.

Author

**_Sufyan_**
_
BS Information Technology (BSIT)
Aspiring Machine Learning Engineer_
