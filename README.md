# AI-PoweredAnimalRiskClassificationSystem
An AI model that predicts whether an animal is dangerous based on symptoms using Random Forest. Includes preprocessing, classification, and visualization for accurate and efficient analysis.

Project Overview

This project focuses on building an AI-based classification model to predict whether an animal is safe or dangerous based on given symptoms. The dataset includes features like animal name and five different symptoms, along with a target column “Dangerous” (Yes/No).

Objective

To develop a machine learning model that can accurately classify animal conditions using symptom-based data and evaluate its performance.

Dataset

Source: Kaggle
Format: CSV
Features:
1.Animal Name
2.Symptom1
3.Symptom2
4.Symptom3
5.Symptom4
6.Symptom5
7.Dangerous (Yes/No)

Tools & Technologies Used

Python
Google Colab
NumPy
Pandas
Matplotlib
Scikit-learn

Data Preprocessing

1.Uploaded dataset to Google Colab.
2.Checked for missing/null values.
3.Handled missing data appropriately.
Converted categorical target values:
Yes → 1
No → 0
4.Encoded categorical features using suitable techniques

Model Used

1.Random Forest Classifier
2.Trained the model on processed data
3.Performed train-test split for evaluation

Visualization

1.Generated bar chart using Matplotlib
2.Visualized:
1.Number of animals in safe condition
2.Number of animals in danger condition

Model Performance

1.Achieved Accuracy: 98.88%
2.Indicates high prediction capability of the model

Key Features

1.Symptom-based classification
2.Data cleaning and preprocessing
3.Feature encoding
4.Model training and evaluation
5.Visual insights using bar charts

Conclusion

The model successfully predicts animal conditions with high accuracy. Proper data preprocessing and feature handling played a crucial role in improving performance.

Future Improvements

1.Add more data for better generalization
2.Implement hyperparameter tuning
3.Deploy using Flask or Streamlit
4.Add real-time prediction interface

Dhanashri Nitin Borse
BTech IT Student


