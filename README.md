Student Exam Pass Prediction System
Project Overview

The Student Exam Pass Prediction System is a Machine Learning project that predicts whether a student is likely to Pass or Fail in the final examination based on academic and demographic factors. The project uses Logistic Regression for prediction and provides insights through Exploratory Data Analysis (EDA) and interactive visualizations.

The system helps educational institutions identify students who are at risk of failing and enables timely academic interventions to improve student performance.
Problem Statement

Educational institutions collect large amounts of student performance data such as study hours, attendance rates, previous exam scores, parental education levels, and extracurricular activities. Manually analyzing this data to identify at-risk students is difficult and time-consuming.

This project automates the analysis process and predicts student pass/fail outcomes using machine learning techniques.
Objectives

  Analyze student academic performance data.
    Perform data cleaning and preprocessing.
    Conduct Exploratory Data Analysis (EDA).
    Identify factors influencing student success.
    Build a Logistic Regression prediction model.
    Evaluate model performance using classification metrics.
    Categorize students based on risk levels.
    Create an interactive dashboard for visualization.

Dataset Information
Dataset Source

Kaggle
Dataset Name

Student Performance Prediction Dataset
Features Used
Column Name 	Description
Student_ID 	Unique Student Identifier
Gender 	Male/Female
Study_Hours_per_Week 	Weekly study hours
Attendance_Rate 	Attendance percentage
Past_Exam_Scores 	Average previous exam score
Parental_Education_Level 	Parent education level
Internet_Access_at_Home 	Internet availability
Extracurricular_Activities 	Participation in activities
Final_Exam_Score 	Final examination score
Pass_Fail 	Target Variable
Technologies Used

  Python
    Pandas
    NumPy
    Matplotlib
    Seaborn
    Plotly
    Scikit-Learn
    Streamlit

Project Workflow
1. Data Collection

    Load dataset from CSV file.
    Understand dataset structure.
    Identify numerical and categorical variables.

2. Data Preprocessing

    Handle missing values.
    Remove duplicate records.
    Encode categorical variables.
    Drop unnecessary columns.
    Scale numerical features.

3. Exploratory Data Analysis (EDA)

    Study student performance patterns.
    Analyze attendance and study habits.
    Compare pass and fail students.
    Evaluate academic factors.

4. Visualization

    Bar Charts
    Histograms
    Scatter Plots
    Box Plots
    Correlation Heatmaps

5. Risk Analysis

Students are classified into:
High Risk

  Low attendance
    Low study hours
    Poor previous scores

Medium Risk

   Average attendance and performance

Low Risk

   High attendance
    High study hours
    Strong academic history

6. Machine Learning Model

Algorithm Used:

Logistic Regression

Steps:

  Feature Selection
    Train-Test Split
    Model Training
    Prediction
    Probability Estimation

7. Model Evaluation

Metrics Used:

  Accuracy Score
    Precision
    Recall
    F1 Score
    Confusion Matrix
    ROC-AUC Score

8. Dashboard Development

Dashboard Features:

   Pass vs Fail Distribution
    Attendance Analysis
    Study Hours Analysis
    Gender-wise Performance
    Internet Access Impact
    Correlation Heatmap
    Risk Category Analysis

Expected Output

The system predicts whether a student is likely to Pass or Fail and provides visual insights into factors affecting academic success.

Benefits include:

  Early identification of at-risk students
    Better academic planning
    Improved student performance
    Data-driven decision making
    Enhanced institutional success rates

Future Enhancements

  Random Forest Classifier
    XGBoost Model
    Real-time Student Monitoring
    Cloud Deployment
    Mobile Dashboard
    Automated Academic Recommendations
<img width="609" height="470" alt="image" src="https://github.com/user-attachments/assets/70103bf5-4096-4a90-8a13-f924510936e0" />
<img width="618" height="470" alt="image" src="https://github.com/user-attachments/assets/0fc12ec5-dc11-4291-b430-8b97eda32d8d" />
<img width="609" height="470" alt="image" src="https://github.com/user-attachments/assets/ece6c53d-3abd-48d9-9343-8b50c405a6d0" />
<img width="618" height="470" alt="image" src="https://github.com/user-attachments/assets/088ff217-f89f-4ad7-b384-1129ec79d903" />
<img width="618" height="470" alt="image" src="https://github.com/user-attachments/assets/be659812-86c1-4e69-86c1-3c560e30fb54" />
<img width="552" height="491" alt="image" src="https://github.com/user-attachments/assets/b756b438-4161-426d-9ca1-cec7b7068be0" />
<img width="610" height="470" alt="image" src="https://github.com/user-attachments/assets/0541c2c0-e628-4cd9-8d24-9f1c34747144" />
<img width="609" height="470" alt="image" src="https://github.com/user-attachments/assets/b60da955-d708-4aa7-8572-da67d8af3554" />
