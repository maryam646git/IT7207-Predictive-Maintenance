# Predictive Maintenance Using Machine Learning

![IT7207](https://img.shields.io/badge/IT7207-Capstone-7B2CBF?style=for-the-badge)
![Model](https://img.shields.io/badge/Model-XGBoost-6A0DAD?style=for-the-badge)
![Cloud](https://img.shields.io/badge/Cloud-AWS%20SageMaker-7B2CBF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-8A2BE2?style=for-the-badge)

---

## 1. Project Overview

This project develops a machine learning prototype that predicts whether industrial equipment is likely to experience a machine failure based on operational readings.

The project uses the **AI4I 2020 Predictive Maintenance Dataset** and an **XGBoost classifier**. AWS SageMaker Batch Transform is used to generate predictions on cloud infrastructure.

## 2. Dataset

| Description | Details |
|:---|:---|
| Dataset | AI4I 2020 Predictive Maintenance Dataset |
| Records | 10,000 |
| Target | Machine failure |
| Input features | 6 |

The six input features are:

- Type
- Air temperature [K]
- Process temperature [K]
- Rotational speed [rpm]
- Torque [Nm]
- Tool wear [min]

The target variable is `Machine failure`:

- `0` = No failure
- `1` = Failure

Identification fields and failure-mode columns are excluded from model training.

**Dataset source:** UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

---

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

| Dataset | Percentage |
|:---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

A fixed random seed of `42` was used.

---

## 4. Model and Results

The selected model is an **XGBoost classifier**.

### Final Test-Set Performance

| Metric | Result |
|:---|---:|
| Accuracy | **97.53%** |
| Precision (failure class) | **60.94%** |
| Recall (failure class) | **76.47%** |
| F1-score (failure class) | **67.83%** |

### Confusion Matrix

| | Predicted No Failure | Predicted Failure |
|:---|---:|---:|
| Actual No Failure | 1,424 | 25 |
| Actual Failure | 12 | 39 |

The failure class is relatively small, so accuracy alone does not fully describe model performance. Precision, recall and F1-score are also reported.

---

## 5. AWS Cloud Deployment

The trained XGBoost model was deployed using **AWS SageMaker Batch Transform**.

| Deployment Detail | Result |
|:---|:---|
| AWS service | Amazon SageMaker |
| Deployment method | Batch Transform |
| Instance type | `ml.m5.large` |
| Instance count | 1 |
| Test records processed | 1,500 |
| Batch Transform runtime | 108.58 seconds |
| Job status | Completed |

The cloud predictions were compared with local predictions. All **1,500 predictions matched**.

---

## 6. Input Validation

The inference code validates incoming JSON data before prediction.

Validation checks include:

- Missing required fields.
- Unsupported machine Type values.
- Nonnumeric feature values.
- Non-finite numeric values.
- Incorrect content type.

The inference output includes the predicted class, a readable failure-status message, and the model version.

**Model version:** `xgboost-ai4i-v1.0`

---

## 7. Repository Structure

The repository is organised into the following folders:

```text
IT7207-Predictive-Maintenance/
│
├── notebooks/
│   └── IT7207_Capstone.ipynb
│
├── data/
│   ├── ai4i2020.csv
│   ├── batch_input_processed.csv
│   └── batch_predictions.csv
│
├── deployment/
│   ├── inference.py
│   ├── requirements.txt
│   └── test_inference.py
│
├── model_artifacts/
│   ├── final_xgboost_model.pkl
│   └── preprocessor.pkl
│
├── images/
│   └── Project screenshots and graphs
│
├── docs/
│   └── data_dictionary.md
│
├── examples/
│   ├── example_input.json
│   └── example_output.json
│
└── README.md
```

---

## 8. Software Requirements

The SageMaker notebook environment used Python 3.10.20. Local inference validation was also tested using Python 3.11.7.

The project dependencies include:

| Package | Version |
|:---|:---|
| pandas | 2.3.3 |
| NumPy | 1.26.4 |
| XGBoost | 3.2.0 |
| scikit-learn | 1.7.2 |
| joblib | 1.6.0 |
| SageMaker Python SDK | 2.189.0 (cloud notebook environment) |

Install the deployment dependencies from the repository root:

```bash
pip install -r deployment/requirements.txt
```

---

## 9. Running the Project

1. Clone or download this repository.
2. Install the required dependencies.
3. Open `notebooks/IT7207_Capstone.ipynb` in Jupyter Notebook.
4. Follow the notebook cells to inspect the data, train the model and evaluate its performance.
5. Use `deployment/inference.py` for the inference and input-validation workflow.
6. Use the saved model and preprocessor files in `model_artifacts/` for local model loading.

### Running the Input Validation Tests

From the repository root:

```bash
cd deployment
python -m unittest test_inference.py -v
```

The AWS Batch Transform results included in this repository are from the completed cloud run. Repeating the cloud deployment requires a configured AWS account, appropriate permissions, and an S3 bucket.

---

## 10. Limitations

- The AI4I 2020 dataset is synthetic and may not represent all real industrial operating environments.
- The project is a prototype evaluated using a fixed dataset and does not demonstrate continuous real-time monitoring of live industrial machinery.
- Model performance may differ when applied to machines with different operating conditions.

---

## 11. Cleanup

After completing the cloud experiment, the AWS Academy lab environment was stopped. The project artifacts and prediction results were saved locally and uploaded to this repository.

---

## 12. Author

**IT7207 – Cloud Machine Learning Fundamentals**

Predictive Maintenance Capstone Project
