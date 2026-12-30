# EnviroAlert Python Service

Python scripts for training decision tree models on sensor data and generating EnviroAlert predictions.

## Overview

The service reads sensor data from PostgreSQL, trains models for individual devices and uses saved models to generate predictions. The prediction workflow can send notification requests.

## Technology stack

- Python
- Pandas and NumPy
- scikit-learn
- Joblib
- PostgreSQL through psycopg2
- Requests

## Workflows

- `columns_config.py` prepares the sensor column metadata.
- `training_sensor_model.py` reads sensor data, fits decision tree models and saves model artifacts.
- `predicting_sensor_data.py` loads saved models, generates predictions and can send notifications.

The scripts use `scripts/sensor_columns.pkl` for feature metadata. Model artifacts are stored under `scripts/`.

## Local setup

### Prerequisites

- Python 3 and a virtual environment
- Access to the PostgreSQL data used by the scripts
- Access to the receiving service if testing notifications

No dependency manifest is provided. The following packages are identified from the source imports.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy psycopg2-binary joblib scikit-learn requests
```

Review database connection and notification settings in the scripts before running them. Keep credentials out of version control. The required database schema and service addresses depend on the environment.

## Run

Run scripts from the repository root so relative artifact paths resolve.

```bash
python columns_config.py
python training_sensor_model.py
python predicting_sensor_data.py
```

Review the scripts and existing artifacts first. These scripts can write model files or send notification requests. The commands have not been tested against a live database or notification service.

## Project structure

```text
columns_config.py          Feature metadata preparation
training_sensor_model.py   Model training
predicting_sensor_data.py  Prediction and notification workflow
scripts/                   Saved models and feature metadata
```
