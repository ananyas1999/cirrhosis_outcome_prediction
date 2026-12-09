# Multi-Class Prediction of Cirrhosis Outcomes

Notebooks that predict the multi-class `Status` outcome for cirrhosis patients and compare modeling approaches across several experiment versions. The submission labels used in the notebooks are `Status_C`, `Status_CL`, and `Status_D`.

## Notebooks

The MLflow-tracked experiment series iterates on preprocessing and tuning:

- `v1 with mlflow` - baseline tracked experiment.
- `v2 (Edema OHE)` - one-hot encoding for the `Edema` column.
- `v3 (Edema OHE and custom outlier removal)` - adds custom outlier removal.
- `v4 (Edema OHE and Robust Scaling)` - adds robust scaling.
- `v5 (OHE for all columns, Robust Scaling, HyperOpt Tuning)` - one-hot encoding for all categorical columns, robust scaling, and HyperOpt hyperparameter tuning.
- `v6 (Edema OHE, Robust Scaling, HyperOpt Tuning)` - Edema one-hot encoding with robust scaling and HyperOpt tuning. Per the original project notes, v6 contains the model with the best log loss and was the version used for the Kaggle submissions.
- `v7 (OHE for all columns, Robust Scaling, Missing Value Imputation, HyperOpt Tuning)` - adds missing value imputation on top of the v5 approach.

There are also earlier non-MLflow versions (`Multi_Class_Prediction_of_Cirrhosis_Outcomes_v1.ipynb`, `v3`, and `v5`).

## Approach

- The target is the `Status` column, encoded for multi-class classification, with an 80/20 train/test split (`train_test_split` with `test_size=0.2`) for evaluation before retraining on the full training data to generate test predictions.
- Models tried across the notebooks include XGBoost, Random Forest, SVC, Logistic Regression, K-Nearest Neighbors, and CatBoost.
- Preprocessing variations across versions include one-hot encoding, robust scaling, custom outlier removal, and missing value imputation.
- The MLflow versions log parameters, metrics, and tags for each run (`mlflow.log_params`, `mlflow.log_metrics`, `mlflow.set_tag`) with the tracking URI set to Databricks.

## Data

The notebooks read `train.csv`, `cirrhosis.csv`, and `test.csv`. These data files are not included in this repository, so they need to be placed alongside the notebook before running it.

## Running

1. Install the Python dependencies from `requirements.txt`.
2. Place `train.csv`, `cirrhosis.csv`, and `test.csv` next to the notebook you want to run.
3. For the MLflow versions, create a Databricks account (community edition) and enter the workspace link and your user credentials manually when running the notebook, so experiments log to the Databricks-managed MLflow server. The notebooks were originally run in Google Colab, which provides the `google.colab` import used for the Databricks login step.
