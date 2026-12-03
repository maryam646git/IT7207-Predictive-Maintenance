# Data Dictionary

## Project: Predictive Maintenance Using Machine Learning

This project uses the AI4I 2020 Predictive Maintenance Dataset to predict whether a machine will experience a failure.

### Input Features

The model uses six input features:

| Feature | Description | Data Type | Unit / Values |
|---|---|---|---|
| Type | Machine quality/product type | Categorical | L, M, H |
| Air temperature [K] | Ambient air temperature | Numeric | Kelvin (K) |
| Process temperature [K] | Machine process temperature | Numeric | Kelvin (K) |
| Rotational speed [rpm] | Machine rotational speed | Numeric | Revolutions per minute (rpm) |
| Torque [Nm] | Machine torque | Numeric | Newton-metres (Nm) |
| Tool wear [min] | Accumulated tool wear | Numeric | Minutes (min) |

### Target Variable

| Variable | Description | Values |
|---|---|---|
| Machine failure | Indicates whether the machine experienced a failure | 0 = No failure, 1 = Failure |

### Features Excluded from Model Training

The following columns are excluded from the model inputs:

- UDI and Product ID: identification fields.
- TWF: Tool Wear Failure.
- HDF: Heat Dissipation Failure.
- PWF: Power Failure.
- OSF: Overstrain Failure.
- RNF: Random Failure.

The failure-mode columns are excluded to prevent the model from using information that directly identifies failure causes.

### Dataset Information

- Dataset: AI4I 2020 Predictive Maintenance Dataset
- Number of records: 10,000
- Input features: 6
- Target variable: Machine failure
- Model: XGBoost Classifier
