# Predictive Maintenance Using Machine Learning

## Project Overview
This project develops a predictive maintenance system using machine learning to predict machine failures based on operational data.

The project uses the AI4I 2020 Predictive Maintenance Dataset and an XGBoost classifier.

## Dataset
- Dataset: AI4I 2020 Predictive Maintenance Dataset
- Total records: 10,000
- Target variable: Machine failure
- Input features: Type, Air temperature, Process temperature, Rotational speed, Torque, and Tool wear.

## Methodology
1. Data exploration and preprocessing.
2. Stratified training, validation, and test split.
3. Majority-class baseline comparison.
4. XGBoost model training.
5. Controlled model comparison.
6. Evaluation using accuracy, precision, recall, and F1-score.
7. AWS SageMaker Batch Transform deployment.
8. Valid and invalid input testing.

## Final Model Results
| Metric | Result |
|---|---:|
| Accuracy | 97.53% |
| Precision | 60.94% |
| Recall | 76.47% |
| F1-score | 67.83% |

## AWS Deployment
- Service: Amazon SageMaker Batch Transform
- Instance: ml.m5.large
- Test records: 1,500
- Status: Completed

## Project Files
- Jupyter Notebook
- Dataset and prediction results
- XGBoost model and preprocessor
- Inference code and requirements
- Project screenshots

## Technologies
Python, Pandas, NumPy, Scikit-learn, XGBoost, AWS SageMaker, Amazon S3, and Jupyter Notebook.

## Author
IT7207 Capstone Project
