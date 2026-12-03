# Predictive Maintenance Using Machine Learning

## 1. Project Overview

This project develops a machine learning prototype that predicts whether industrial equipment is likely to experience a machine failure based on operational readings.

The project uses the AI4I 2020 Predictive Maintenance Dataset and an XGBoost classifier. AWS SageMaker Batch Transform is used to generate predictions on cloud infrastructure.

## 2. Dataset

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Records:** 10,000
- **Target:** Machine failure
- **Input features:** 6

The six input features are:
- Type
- Air temperature [K]
- Process temperature [K]
- Rotational speed [rpm]
- Torque [Nm]
- Tool wear [min]

The target variable is `Machine failure`:
- 0 = No failure
- 1 = Failure

Identification fields and failure-mode columns are excluded from model training.

**Dataset source:** UCI Machine Learning Repository  
https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

## 3. Methodology

The project workflow includes:

1. Dataset exploration and inspection.
2. Data preprocessing and categorical encoding.
3. Stratified training, validation and test split.
4. Majority-class baseline comparison.
5. XGBoost model training.
6. Controlled model comparison.
7. Final model selection and evaluation.
8. AWS SageMaker Batch Transform deployment.
9. Valid and invalid input testing.

The data was divided into:
- Training: 70%
- Validation: 15%
- Testing: 15%

A fixed random seed of 42 was used.

## 4. Model and Results

The selected model is an XGBoost classifier.

Final test-set results:

| Metric | Result |
|---|---:|
| Accuracy | 97.53% |
| Precision (failure class) | 60.94% |
| Recall (failure class) | 76.47% |
| F1-score (failure class) | 67.83% |

Confusion matrix:

| | Predicted No Failure | Predicted Failure |
|---|---:|---:|
| Actual No Failure | 1424 | 25 |
| Actual Failure | 12 | 39 |

The failure class is relatively small, so accuracy alone does not fully describe model performance. Precision, recall and F1-score are also reported.

## 5. AWS Cloud Deployment

The trained XGBoost model was deployed using AWS SageMaker Batch Transform.

- **AWS service:** Amazon SageMaker
- **Deployment method:** Batch Transform
- **Instance type:** ml.m5.large
- **Instance count:** 1
- **Test records processed:** 1,500
- **Batch Transform runtime:** 108.58 seconds
- **Job status:** Completed

The cloud predictions were compared with local predictions. All 1,500 predictions matched.

## 6. Input Validation

The inference code validates incoming JSON data before prediction.

The validation checks include:

- Missing required fields.
- Unsupported machine Type values.
- Nonnumeric feature values.
- Non-finite numeric values.
- Incorrect content type.

The inference output includes the predicted class and a readable failure-status message.

## 7. Repository Contents

| File | Description |
|---|---|
| `IT7207_Capstone (2) (4).ipynb` | Main project notebook |
| `ai4i2020.csv` | Original dataset |
| `final_xgboost_model.pkl` | Trained model |
| `preprocessor.pkl` | Preprocessing transformer |
| `inference.py` | Inference and input-validation functions |
| `requirements.txt` | Python dependencies |
| `data_dictionary.md` | Feature descriptions |
| `example_input.json` | Example raw input |
| `example_output.json` | Example prediction response |
| `test_inference.py` | Input validation tests |
| `batch_input_processed.csv` | Processed batch input |
| `batch_predictions.csv` | Batch prediction results |
| `IT7207_Capstone_Backup (1).zip` | Project backup |
| `mod4-demo*.PNG` | Project screenshots |

## 8. Software Requirements

The project was developed and tested using:

- Python 3.10.20
- pandas 2.3.3
- NumPy 1.26.4
- XGBoost 3.2.0
- scikit-learn 1.7.2
- joblib 1.6.0
- SageMaker Python SDK 2.189.0

Install the project dependencies using:

```bash
pip install -r requirements.txt
```

## 9. Running the Project

1. Download or clone this repository.
2. Install the dependencies.
3. Open the Jupyter notebook.
4. Follow the notebook cells to inspect the data, train the model and evaluate its performance.
5. Use `inference.py` for the inference input-validation workflow.
6. Use the saved model and preprocessor files for local model loading.

The AWS Batch Transform results included in this repository are from the completed cloud run. Repeating the cloud deployment requires a configured AWS account, appropriate permissions, and an S3 bucket.

## 10. Limitations

- The AI4I 2020 dataset is synthetic and may not represent all real industrial operating environments.
- The project is a prototype evaluated using a fixed dataset and does not demonstrate continuous real-time monitoring of live industrial machinery.
- Model performance may differ when applied to machines with different operating conditions.

## 11. Cleanup

After completing the cloud experiment, the AWS Academy lab environment was stopped. The project artifacts and prediction results were saved locally and uploaded to this repository.

## 12. Author

IT7207 - Cloud Machine Learning Fundamentals  
Predictive Maintenance Capstone Project
