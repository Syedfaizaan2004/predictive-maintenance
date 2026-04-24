# Turbofan Engine RUL Prediction

This repository was prepared as a **college machine learning project** focused on predicting the **Remaining Useful Life (RUL)** of turbofan engines from multivariate sensor readings. Based on the raw file names in `raw/` (`train_FD001.txt`, `test_FD001.txt`, and `RUL_FD001.txt`), the repository appears to use the **FD001 subset of the NASA C-MAPSS dataset**.

The workflow is organized around notebooks for data loading, exploratory analysis, feature engineering, model training, and result visualization. The repository also includes processed datasets and saved machine learning and deep learning model artifacts.

## Project Purpose

This project was developed for a college ML project to demonstrate a complete machine learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model building, and performance visualization on a real predictive maintenance problem.

## Project Snapshot

- Raw source files: `train_FD001.txt`, `test_FD001.txt`, `RUL_FD001.txt`
- Processed training set: `20,631` rows, `27` columns, `100` engines
- Processed test set: `13,096` rows, `27` columns, `100` engines
- Feature-engineered training set: `20,631` rows, `66` columns
- Feature-engineered test set: `13,096` rows, `66` columns
- Saved models: `Random Forest`, `XGBoost`, `LSTM`, `GRU`

## Repository Structure

```text
.
|-- Notebook/
|   |-- Data_Loading.ipynb
|   |-- EDA_Analysis.ipynb
|   |-- Feature_Engineering.ipynb
|   |-- ML_models.ipynb
|   |-- DL_model.ipynb
|   `-- Result_Visualization.ipynb
|-- raw/
|   |-- train_FD001.txt
|   |-- test_FD001.txt
|   `-- RUL_FD001.txt
|-- Processed/
|   |-- train_cleaned.csv
|   |-- test_cleaned.csv
|   |-- train_processed.csv
|   |-- test_processed.csv
|   |-- train_features.csv
|   `-- test_features.csv
|-- models/
|   |-- random_forest.pkl
|   |-- xgboost.pkl
|   |-- lstm_model.h5
|   |-- gru_model.h5
|   `-- dl_scaler.pkl
```

## Suggested Notebook Flow

The notebook names suggest the following execution order:

1. `Notebook/Data_Loading.ipynb`
2. `Notebook/EDA_Analysis.ipynb`
3. `Notebook/Feature_Engineering.ipynb`
4. `Notebook/ML_models.ipynb` or `Notebook/DL_model.ipynb`
5. `Notebook/Result_Visualization.ipynb`

## Data and Features

The processed datasets contain:

- Engine identifier and cycle count
- Operating settings
- Sensor measurements
- RUL target values

The feature-engineered datasets extend the base inputs with derived signals such as:

- Rolling or grouped means
- Standard deviations
- Sensor trend slopes
- A `health_index` feature

## Models Included

The `models/` directory currently contains:

- `random_forest.pkl`
- `xgboost.pkl`
- `lstm_model.h5`
- `gru_model.h5`
- `dl_scaler.pkl`

This suggests the project compares classical regression approaches with sequence-based deep learning models for RUL prediction.

## Environment Notes

Two local virtual environments are present:

- `venv/` uses `Python 3.14.4` and includes packages such as `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, and `xgboost`
- `venv_tf/` uses `Python 3.12.13` and includes `tensorflow 2.16.1` and `keras 3.14.0`

If you want one environment for the full workflow, using **Python 3.12** is the safer option because TensorFlow support is more predictable there.

Example setup:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## How To Run

Activate the environment you want and start Jupyter:

```bash
source .venv/bin/activate
jupyter notebook
```

Then open the notebooks in `Notebook/` and run them in the suggested order above.
